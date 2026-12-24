#  AWS EC2 → Azure VM with Azure Migrate
Full video walthrough: https://www.linkedin.com/posts/anwrahmd_azure-aws-cloudmigration-ugcPost-7540910167736090625-EeJO/

A step-by-step runbook for reproducing this migration. Each step has:
- **Why:** what the step does and why it's needed
- **✅ Validate:** how to prove it worked before moving on

**Time:** about 4–5 hours (roughly half of it waiting) · **Cost:** about $1/hour while running 

> **Naming:** replace `<name>` with your own short lowercase name everywhere (the original run used `anwar`).

---

## Phases at a glance

```mermaid
flowchart TD
    P0["0 · Pre-flight<br/>accounts, MFA, IAM, quotas, CLI logins"] --> P1
    P1["1 · Azure landing zone<br/>Terraform · free"] --> P2
    P2["2 · Azure Migrate project<br/>+ target resource group"] --> P3
    P3["3 · AWS source + appliance<br/>Terraform · billing starts"] --> P4
    P4["4 · Install + register appliance"] --> P5
    P5["5 · Enable replication<br/>agent push → initial sync"] --> P6
    P6["6 · Test migration<br/>isolated VNet"] --> P7
    P7["7 · Cutover + verify"] --> P8
    P8["8 · Teardown"]
```

**Suggested sessions:**
- **Session 1 (free):** phases 0–2, plus `terraform plan` on AWS
- **Session 2:** phases 3–5. Initial replication can run overnight.
- **Session 3:** phases 6–8

---

## Phase 0: Pre-flight

### 0.1 Tools
```bash
terraform -version   # 1.5+
aws --version        # brew install awscli if missing
az --version         # brew install azure-cli if missing
```

### 0.2 AWS account
1. Create the account on the **Paid plan**. The Free plan only allows small instance types, and this lab needs t3.medium and c7a.2xlarge. New-account credits still apply on the Paid plan.
2. Add **MFA to the root user**: account menu → **Security credentials** → **Assign MFA device**.
3. Create an IAM user for Terraform: **IAM → Users → Create user** → `terraform-lab-<name>`, with **no console access**.
   - Attach policies directly: `AmazonEC2FullAccess`, `ServiceQuotasReadOnlyAccess`
   - **Security credentials → Create access key → CLI**
4. Connect the CLI. **Paste keys only into this prompt**, never into chat, screenshots or Git.
   ```bash
   aws configure          # region: your deployment region, output: json
   aws sts get-caller-identity
   ```
   ✅ **Validate:** the `Arn` ends in `user/terraform-lab-<name>`, not root.

> **Why a dedicated user:** if the key leaks, it can only touch EC2, not billing or IAM. You delete it at teardown.

### 0.3 AWS region and vCPU quota
New accounts may be locked to one region, so use the region your console opens in. The original run used **us-east-2 (Ohio)**.
```bash
aws configure set region us-east-2
aws service-quotas get-service-quota --service-code ec2 --quota-code L-1216C47A --query "Quota.Value"
```
The lab needs **10 vCPUs** (2 for the source + 8 for the appliance). New accounts often start at **5**.

If it's under 10: **Console → Service Quotas → Amazon EC2 → Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances → Request increase → 16**, in the **same region**.

✅ **Validate:** the command returns `16.0` once approved, which can take minutes to a day.

### 0.4 Azure subscription and CLI login
```bash
az login --tenant <your-tenant-id>     # going through the tenant forces the MFA prompt
az account list --all --query "[].{name:name, state:state, id:id}" -o table
```
✅ **Validate:** your subscription shows **State: Enabled**. A **Disabled** subscription, such as expired student credit, blocks everything.

### 0.5 Your public IP
```bash
curl -s https://checkip.amazonaws.com
```
Add `/32` to the end; that's `my_ip_cidr` in both tfvars files.
> ⚠️ **If you change networks** (home, library, hotspot), this IP changes and RDP gets blocked. Update `my_ip_cidr` in both files and run `terraform apply` on both sides again.

---

## Phase 1: Azure landing zone (Terraform)

```bash
cd azure-side
cp terraform.tfvars.example terraform.tfvars
```
Edit `terraform.tfvars`:
```hcl
subscription_id = "<your-subscription-id>"
yourname        = "<name>"
location        = "eastus"
my_ip_cidr      = "<your-ip>/32"
```
```bash
terraform init
terraform plan     # expect: Plan: 8 to add
terraform apply
```

**What it builds:**

| Resource | Purpose |
|---|---|
| `rg-migrate-net-<name>` | Terraform-owned resource group |
| `vnet-migrate-<name>` 10.1.0.0/16 + `snet-workloads` 10.1.1.0/24 | Production network for the final VM |
| `vnet-migrate-test-<name>` 10.2.0.0/16 + `snet-test` 10.2.1.0/24 | **Isolated** network for the test migration, with no peering |
| `nsg-migrate-<name>` + 2 subnet associations | RDP from your IP only, applied to both subnets |

✅ **Validate:** `Apply complete! Resources: 8 added`

> **Why build this first:** empty networks are free, and it's the "landing zone": the migrated server arrives somewhere already secured, with a safe place to test.

---

## Phase 2: Azure Migrate project + target resource group

### 2.1 Create the project
**Portal → Azure Migrate → All projects → Create project**
- Resource group: **Create new** → `rg-migrate-<name>`
- Project: `migrate-project-<name>` · Geography: **United States**

> ⚠️ **Don't** put the project in `rg-migrate-net-<name>`. Azure Migrate adds a vault and storage to the project's group, and `terraform destroy` will fail if Terraform's group contains resources it didn't create.

### 2.2 Create the target resource group in the target region
The replication wizard only lists resource groups in the **target region**. The project's group may land in a different region (Central US in the original run), so create the target group up front:
```bash
az group create -n rg-migrate-target-<name> -l eastus
```
✅ **Validate:**
```bash
az group list --query "[?contains(name,'migrate')].{name:name, location:location}" -o table
```

---

## Phase 3: AWS source + appliance (Terraform) — billing starts here

```bash
cd ../aws-side
cp terraform.tfvars.example terraform.tfvars
```
Edit `terraform.tfvars`:
```hcl
aws_region               = "us-east-2"
yourname                 = "<name>"
my_ip_cidr               = "<your-ip>/32"
source_admin_password    = "<12+ chars, upper, lower, number, symbol, no ' >"
appliance_admin_password = "<a different one>"
winrm_allowed_cidrs      = []
```
```bash
terraform init
terraform plan     # expect: Plan: 16 to add
terraform apply
terraform output
```

**What it builds:**

| Resource | Purpose |
|---|---|
| VPC, subnet, internet gateway, route table | Shared private network with outbound internet |
| Source EC2, `t3.medium`, fixed IP `10.0.1.20` | The server being migrated. `user_data` opens File & Printer Sharing + WMI for the agent push, sets `LocalAccountTokenFilterPolicy`, and sets the SAN policy to OnlineAll. |
| Appliance EC2, `c7a.2xlarge`, fixed IP `10.0.1.10` | **8 physical cores**, 80 GB OS + **620 GB data disk**, formatted at boot |
| 2 security groups + 7 rules | Each port open only to the machine that needs it |

> **Why c7a.2xlarge:** the appliance checks **physical cores**. A c5.2xlarge has 8 vCPUs but only 4 physical cores and **fails**. C7a has no SMT, so 8 vCPU = 8 cores.

⏳ **Wait about 10 minutes** for Windows to boot and run `user_data`.

✅ **Validate:** RDP to both public IPs as `Administrator`. On the appliance:
```powershell
(Get-CimInstance Win32_Processor).NumberOfCores    # expect 8
Get-Volume | Where FileSystemLabel -eq 'ApplianceData'   # expect ~620 GB
```

---

## Phase 4: Install and register the replication appliance

### 4.1 Generate the registration key (portal, on your computer)
1. **migrate-project-<name>** → click **"Click here"** in the blue banner to open the **classic experience**.
2. **Azure Migrate: Server Migration** → **Discover**.
3. Azure VM → **Physical or other (AWS, GCP, Xen, etc.)** → target region **East US** (it **can't be changed later**) → confirm → **Create resources**.
4. **Generate key** and save it.

### 4.2 Install (on the appliance, over RDP)
1. In Edge, download `https://aka.ms/V2ARcmApplianceCreationPowershellZip` (about 3.8 GB).
2. **Extract All**. Don't run scripts from inside the zip view.
3. In **PowerShell as Administrator**:
   ```powershell
   cd C:\Users\Administrator\Downloads\DRAppliance\DRAppliance
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
   .\DRInstaller.ps1
   ```
   ✅ Look for `Cache drive is set to D:\` (the 620 GB disk) and, after 10–20 minutes, `Installation completed successfully.`

### 4.3 Configure (Appliance Configuration Manager)
Open it from the desktop shortcut **Microsoft Azure Appliance Configuration Manager**:
```powershell
Start-Process "$env:USERPROFILE\Desktop\Microsoft Azure Appliance Configuration Manager.lnk"
```

| Step | Enter | Why |
|---|---|---|
| Prerequisites | Let them run → all green | The CPU check fails on non-c7a sizes; see the troubleshooting table |
| Connectivity | **NAT IP** → `10.0.1.10` | The source can't resolve the appliance's Windows hostname in VPC DNS, but the private IP always works |
| Register | Friendly name, the key, **Login** → device code → your Azure account | Links the appliance to your vault |
| vCenter | Tick **"I do not have vCenter Server…"** | This is a physical/AWS migration |
| Physical server credentials | Windows · `srcadmin` · `Administrator` / source password | Used to push-install the Mobility agent |
| Add server | `10.0.1.20` (private IP) · `srcadmin` | The server to migrate |

Final configuration takes **about 30 minutes**. **Don't close the browser.**
If it fails with `PS_Configurator.ps1 ... -Register`, click **Retry**. It often succeeds the second time.

✅ **Validate:** *"Completed appliance configuration successfully."* On the source:
```powershell
Test-NetConnection 10.0.1.10 -Port 443    # TcpTestSucceeded : True
Test-NetConnection 10.0.1.10 -Port 9443   # TcpTestSucceeded : True
```

---

## Phase 5: Enable replication

Classic **Server Migration** page → **Replicate**:

| Field | Value |
|---|---|
| Virtualized? | **Physical or other (AWS, GCP, Xen…)** |
| On-premises appliance | Your appliance (shown as `… (Simplified)`) |
| Guest credentials | `srcadmin` |
| Import migration settings | **No** |
| Target VM security type | **Standard** (EC2 Windows images are usually BIOS / Gen1, and Trusted Launch needs UEFI) |
| Server | Tick the source (`EC2AMAZ-…`) |
| Resource group | **`rg-migrate-target-<name>`** |
| Hybrid Benefit / license boxes | **Unticked** (only for organizations that already own licenses) |
| Cache storage | Default |
| VNet / subnet | `vnet-migrate-<name>` / `snet-workloads` |
| Availability | No infrastructure redundancy |
| VM size | **Check this.** Pick a 2-vCPU size you have quota for (see 5.1) |
| Disks | Standard SSD |

✅ **Validate:** **Jobs → Enable replication**: *"Installing Mobility Service and enabling replication"* → **Successful** (about 20 minutes).

### 5.1 Check the target size and quota
Azure Migrate may auto-select a size from a family where your quota is **0** (the original run got `Standard_M8-2ms`). Check before testing:
```bash
# Target size and replication state
az rest --method get --url "https://management.azure.com/subscriptions/<sub-id>/resourceGroups/rg-migrate-<name>/providers/Microsoft.RecoveryServices/vaults/<vault-name>/replicationProtectedItems?api-version=2023-08-01" \
  --query "value[].{name:properties.friendlyName, state:properties.protectionStateDescription, size:properties.providerSpecificDetails.targetVmSize}" -o table

# Quota per VM family
az vm list-usage --location eastus --query "[?contains(name.localizedValue,'Standard D') || name.value=='cores'].{name:name.localizedValue, used:currentValue, limit:limit}" -o table
```
To change the size: **Replicated item → Compute and Network → Edit → size → Save.** The original run used `Standard_D2s_v4`. B-series sizes weren't offered in the list.

✅ **Validate:** **state = Protected**, size = a 2-vCPU size with quota available.

> **Finding the replicated item reliably:** Portal → resource group `rg-migrate-<name>` → **Recovery Services vault** → **Replicated items** → your server.

---

## Phase 6: Test migration

1. Replicated item → **Test migration** (or **Test Failover**) → VNet **`vnet-migrate-test-<name>`**.
2. Give the test VM a temporary public IP:
   ```bash
   RG=rg-migrate-target-<name>
   VM=$(az vm list -g $RG --query "[0].name" -o tsv)
   NIC_ID=$(az vm show -g $RG -n $VM --query "networkProfile.networkInterfaces[0].id" -o tsv)
   NIC_NAME=$(az network nic show --ids $NIC_ID --query name -o tsv)
   NIC_RG=$(az network nic show --ids $NIC_ID --query resourceGroup -o tsv)
   IPCFG=$(az network nic show --ids $NIC_ID --query "ipConfigurations[0].name" -o tsv)
   PIP_ID=$(az network public-ip create -g $RG -n pip-test --sku Standard --query publicIp.id -o tsv)
   az network nic ip-config update -g $NIC_RG --nic-name $NIC_NAME -n $IPCFG --public-ip-address $PIP_ID
   az network public-ip show --ids $PIP_ID --query ipAddress -o tsv
   ```
3. RDP in with the **source** credentials and run `hostname`.

✅ **Validate:** the hostname matches the EC2 source, and the private IP is in `10.2.1.x` (isolated).

**Clean up:**
```bash
az network nic ip-config update -g $NIC_RG --nic-name $NIC_NAME -n $IPCFG --remove publicIpAddress
az network public-ip delete --ids $PIP_ID
```
Then in the portal: **Clean up test migration** → tick **Testing is complete** → OK.
✅ `az vm list -g rg-migrate-target-<name> -o table` returns nothing.

---

## Phase 7: Cutover

1. Replicated item → **Migrate** → **Shut down machines before migration: Yes** → Migrate.
   > Shutting the source down freezes its data, so the final sync captures everything.
2. When it's done, attach a public IP to the new VM (same commands as Phase 6, with `-n pip-migrated`).
3. RDP in and run:
   ```powershell
   hostname
   ipconfig | findstr IPv4
   ```

✅ **Validate:** the source hostname, and an IPv4 address in **`10.1.1.x`** (the production subnet).

---

## Phase 8: Teardown (order matters)

```bash
# 1. Portal: replicated item → Complete Migration (stops replication)

# 2. Migrated VM + disk + NIC + public IP (goes first: its NIC uses Terraform's subnet)
az group delete -n rg-migrate-target-<name> --yes

# 3. Azure Migrate resources. Remove the delete lock on the cache storage first.
az lock list -g rg-migrate-<name> -o table
az lock delete --ids $(az lock list -g rg-migrate-<name> --query "[].id" -o tsv)
az group delete -n rg-migrate-<name> --yes

# 4. Azure network
cd azure-side && terraform destroy      # expect 8 destroyed

# 5. AWS
cd ../aws-side && terraform destroy     # expect 16 destroyed
```
6. **AWS IAM → Users → `terraform-lab-<name>` → Delete** (this removes the access key).
7. **Entra ID → App registrations → All applications**: delete anything named after the appliance.

**✅ Verify nothing is left billing:**
```bash
aws ec2 describe-instances --query "Reservations[].Instances[?State.Name!='terminated'].InstanceId" --output text
aws ec2 describe-volumes --query "Volumes[].VolumeId" --output text
aws ec2 describe-addresses --query "Addresses[].PublicIp" --output text
aws ec2 describe-snapshots --owner-ids self --query "Snapshots[].SnapshotId" --output text
az resource list --query "[].{name:name, rg:resourceGroup}" -o table
```
All empty, except `NetworkWatcher_<region>`, which Azure creates automatically for free.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `terraform plan`: *subscription ID is not known by Azure CLI* | Subscription disabled, or stale CLI login | `az account list --all -o table`; check **State**. `az logout && az login --tenant <id>` |
| `AADSTS50076` MFA error on `az login` | The tenant requires MFA | `az login --tenant <tenant-id>` |
| Can't switch the AWS console region ("project assigned to us-east-2") | New-account region scoping | Deploy in the assigned region; request the quota there |
| EC2 launch fails on vCPU limit | New-account quota (often 5) | Raise **Running On-Demand Standard** to 16 in the deployment region |
| Appliance: *"The server has only 4 CPU cores"* | SMT: 8 vCPUs = 4 physical cores | Use **c7a.2xlarge**; change `appliance_instance_type` and `terraform apply` (in place) |
| Launch blocked for t3.medium or c7a on the AWS Free plan | Free plan only allows small instance types | Upgrade to the **Paid plan** |
| Appliance final configuration fails (`PS_Configurator.ps1 -Register`) | Services not fully up yet | Click **Retry** |
| Target resource group not listed in the replication wizard | Group is in a different region | Create one in the target region (Phase 2.2) |
| Quota warning: `standardMSFamily` limit 0 | Auto-selected M-series size | Change the size in **Compute and Network** (Phase 5.1) |
| RDP "couldn't connect" | Your public IP changed | Update `my_ip_cidr` in both tfvars and apply. Test with `nc -vz -G 5 <ip> 3389` |
| `az group delete` → `ScopeLocked` | Delete lock on the cache storage | `az lock delete` (Phase 8, step 3) |
| Portal counters show 0 migrations | Counters lag | Use the vault's **Replicated items** or `az rest` |

---

## Security notes

- Passwords in `terraform.tfvars` and `user_data` are **lab-only**. `user_data` can be read from instance metadata, and the state file stores values in plain text. `.gitignore` excludes `*.tfstate` and `terraform.tfvars`, so **never commit them**.
- **Never paste access keys or secrets into chat, screenshots or code.** If one is exposed, deactivate it, delete it and create a new one.
- RDP to a single `/32` is a lab shortcut. In production, use **Azure Bastion / AWS Session Manager** and **site-to-site VPN or ExpressRoute** for replication traffic.

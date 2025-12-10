# Ansible Automation Platform (AAP) Setup Guide

This guide walks you through deploying the SSRS restart playbook in AAP's web UI.

## Prerequisites

- AAP instance running and accessible: https://aap.corp.riotinto.org/
- This Git repository accessible from AAP (SSH key or HTTPS credentials configured).
- WinRM connectivity already tested to your ReportServers hosts (tested via ssrs_test.yaml).

## Step 1: Create a Project

1. Log into AAP web UI.
2. Navigate to **Projects** (left sidebar).
3. Click **Create project**.
4. Fill in:
   - **Name**: `restart-ssrs-via-ansible`
   - **Organization**: Select your organization.
   - **Source Control Credential Type**: Choose the auth method for your Git repo.
     - If GitHub/GitLab with SSH: create/select an SSH credential.
     - If HTTPS: create a credential with username + token/password.
   - **Source Control URL**: Your repo URL (e.g., `https://github.com/daaaaya/restart-ssrs-via-ansible.git` or SSH equivalent).
   - **Source Control Branch/Tag/Commit**: `main` (or your branch).
5. Click **Save**.
6. AAP will sync the repo. Wait for the sync to complete (you'll see a green checkmark or refresh icon).

## Step 2: Create Machine Credential (WinRM)

1. Navigate to **Credentials** (left sidebar).
2. Click **Create credential**.
3. Fill in:
   - **Name**: `WinRM-ReportServers` (or similar).
   - **Organization**: Your organization.
   - **Credential Type**: Select **Machine** (this handles username/password for WinRM).
4. Under **Details**:
   - **Username**: The domain service account (e.g., `CORP\ansibleuser`).
   - **Password**: The account password.
5. Click **Save**.

## Step 3: Create Inventory

If you don't already have an inventory in AAP that includes your ReportServers hosts:

1. Navigate to **Inventories** (left sidebar).
2. Click **Create inventory**.
3. Fill in:
   - **Name**: `ReportServers` (must match the `hosts:` in your playbook).
   - **Organization**: Your organization.
4. Click **Save**.

If your hosts are already in `inventories/hosts.ini` in the repo, you can:
- Create an inventory and use **Source tab** and point it to your Project to pull from the repo file.
- Set the **Source Path** to `inventories/hosts.ini`.
- This keeps inventory synced with your Git repo.

## Step 4: Create a Job Template

1. Navigate to **Templates** (left sidebar).
2. Click **Create template** → **Create job template**.
3. Fill in:
   - **Name**: `Restart SSRS Services`
   - **Description**: (optional) "Discover and restart SSRS services on report servers."
   - **Job Type**: `Run`
   - **Inventory**: Select `ReportServers` (the one you created above).
   - **Project**: Select `restart-ssrs-via-ansible` (the project you created in Step 1).
   - **Playbook**: Select `SSRS_Restart.yaml` from the dropdown.
   - **Credentials**: Add the WinRM credential you created in Step 2.
     - Click **Credentials** → **Add** → Select `WinRM-ReportServers`.
     - Make sure **Machine** credential type is selected.
4. **Additional Options** (recommended):
   - **Verbosity**: Set to `1 (Verbose)` or `2 (More Verbose)` for better debugging output.
   - **Privilege Escalation**: This is not needed when using admin accounts, but if you need to elevate (become/runas), you can enable this:
     - **Privilege Escalation Method**: `runas` (Windows equivalent of sudo).
     - **Privilege Escalation Username**: Can be the same as the machine user if using WinRM.
5. **Extra variables**:
   - Set the servers by adding this: "server_name: null"
   - Replace null with one server name from ReportServers.yaml
6. Click **Save**.

## Step 5: Run the Job

1. Open the job template you just created (`Restart SSRS Services`).
2. Click the **Launch** button (rocket icon).
3. AAP will execute the playbook and stream the output in real-time.
4. Monitor the job output:
   - You should see the PowerShell discovery output (discovered SSRS service names).
   - Then the restart attempt results for each service.
   - Green ✓ = success, Red ✗ = failed/skipped.

## Step 6: Troubleshooting Common Issues

### Issue: "Host not found" or "Unreachable"
- **Cause**: WinRM connectivity or inventory hosts not set up correctly.
- **Fix**:
  1. Verify the host exists in your inventory and hostname/IP is correct.
  2. Test WinRM connectivity from the AAP server:
     ```powershell
     Test-WSMan -ComputerName your-report-server
     ```
  3. Check that the WinRM credential username/password are correct.
  4. Ensure firewall allows 5986 (HTTPS) or 5985 (HTTP) from AAP server to target.

### Issue: "Permission denied" or "Access Denied"
- **Cause**: WinRM user doesn't have rights to restart services.
- **Fix**:
  1. Verify the user is a local admin or has permissions to control services.
  2. In the job template, enable **Privilege Escalation** with `runas` method.
  3. Re-run the job.

### Issue: "Service not found"
- **Cause**: SSRS service name doesn't match the discovered names.
- **Fix**:
  1. Check the job output for the PowerShell discovery output (look for `stdout_lines`).
  2. Manually RDP to the target server and run:
     ```powershell
     Get-Service | Where-Object { $_.DisplayName -match 'Reporting' }
     ```
  3. Note the exact service name (e.g., `ReportServer$MSSQL2019`).
  4. Update `ssrs_default_candidates` in `SSRS_Restart.yaml` to include the exact name.
  5. Commit and push to your repo; AAP will auto-sync.

## Step 7: Schedule or Use in Workflows (Optional)

### Schedule a recurring job:
1. In the job template, click **Schedules**.
2. Click **Create schedule**.
3. Set frequency (daily, weekly, etc.) and time.
4. Save. The job will run automatically on that schedule.

### Use in a workflow:
1. Create a **Workflow Template** in AAP.
2. Add your `Restart SSRS Services` job template as a step.
3. Configure notifications, approval steps, or dependencies as needed.

### Run remotely
1. Use this to launch the job in Powershell:
run_ansible_job_remotely.ps1 <server_name>

## Quick Reference: AAP Web UI Checklist

- [ ] Project created and synced from Git.
- [ ] WinRM Machine credential created (username, password).
- [ ] Inventory with `ReportServers` group and hosts added.
- [ ] Job template created pointing to `SSRS_Restart.yaml`.
- [ ] Job template credentials include WinRM credential.
- [ ] Test launch on one host with verbosity enabled.
- [ ] Verify output shows service discovery and restart results.

## Next Steps

- Integrate notifications (Slack, email) when jobs succeed or fail.
- Add pre/post-restart health checks (e.g., verify SSRS is responding after restart).
- Consider approval workflows if this is a production change.

For more AAP documentation, see [Red Hat Ansible Automation Platform docs](https://docs.ansible.com/automation-platform/).

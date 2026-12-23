# AZ-900-Azure_Fundamentals
# Microsoft Entra ID Users & Groups Report

A step-by-step operational guide and audit documentation package for generating complete inventory reports of **Microsoft Entra ID** (formerly Azure Active Directory) users and groups. This guide covers both the **no-code GUI export** via the Microsoft Entra Admin Center and an **automated PowerShell script** using the Microsoft Graph SDK.

## 📋 Document Metadata

| Attribute | Details |
| :--- | :--- |
| **Document Type** | Step-by-Step Implementation & Audit Report |
| **Platform** | Microsoft Entra ID (formerly Azure Active Directory) |
| **Tools Covered** | Microsoft Entra Admin Center (GUI) & Microsoft Graph PowerShell |
| **Required Roles** | User Administrator, Groups Administrator, or Global Administrator |
| **Date Prepared** | December 2026 |

---

## 📊 Overview & Reporting Methods

Choose the method that best fits your reporting and audit requirements:

| Method | Best For | Output Format |
| :--- | :--- | :--- |
| **Method 1: Entra Admin Center (GUI)** | Quick, no-code exports of users and groups individually | Separate CSV files (`Users.csv`, `Groups.csv`) |
| **Method 2: Microsoft Graph PowerShell** | Combined audit-ready report showing every user with their assigned groups | Single master CSV report (`EntraID_Users_And_Groups_Report.csv`) |

---

## 🖥️ Method 1: Entra Admin Center (No-Code GUI Export)

### Step 1: Sign in and Export Users
1. Navigate to the [Microsoft Entra admin center](https://entra.microsoft.com) and sign in with at least **User Administrator** or **Global Administrator** permissions.
2. Go to **Identity → Users → All users**.
3. *(Optional)* Click **Add filter** on the top toolbar to narrow the export (e.g., *Member* accounts or *Enabled* accounts only).
4. Click **Download users** on the top command bar.
5. Keep the default CSV filename or rename it, then click **Start**.

> **✓ Verification Check:** Confirm a notification appears in the top-right bell icon indicating the bulk download request has been submitted.

### Step 2: Download Bulk Operation Results
1. Under **Users** in the left navigation pane, select **Bulk operation results**.
2. Locate your export job. Once the status changes from `In progress` to `Succeeded`, click the filename link to download the `.csv` file.
3. If errors occur, download the error log from the same screen to inspect the details.

> **✓ Verification Check:** Open the CSV in Excel or a text editor and confirm columns such as `userPrincipalName`, `displayName`, `surname`, and `userType` are populated.

### Step 3: Export Groups & Memberships
1. Go to **Identity → Groups → All groups**.
2. Review all Security and Microsoft 365 groups along with their membership types (*Assigned* or *Dynamic*).
3. Click **Download groups** on the top command bar to export the master list of groups.
4. *(Optional)* To extract members of a specific group, select the group → **Members** → **Download members**.

> **✓ Verification Check:** Open the exported CSV to confirm group names, object IDs, group types, and membership types appear accurately.

---

## ⚡ Method 2: Microsoft Graph PowerShell (Combined Audit Report)

Because the admin center exports users and groups into separate files, use the **Microsoft Graph PowerShell SDK** to generate a single master audit report mapping every user to their assigned groups.

### Prerequisites
- Windows PowerShell (Run as Administrator)
- One of the following roles: **User Administrator**, **Groups Administrator**, or **Global Administrator**

### Step 4: Install and Connect to Microsoft Graph
1. Open **Windows PowerShell as Administrator**.
2. Install the Microsoft Graph module if not already installed:
   ```powershell
   Install-Module Microsoft.Graph -Scope CurrentUser -Force
   ```
3. Connect to your Entra ID tenant with read-only reporting permissions:
   ```powershell
   Connect-MgGraph -Scopes "User.Read.All", "Group.Read.All", "Directory.Read.All"
   ```
4. Sign in with your administrator account and accept the permissions consent prompt.

> **✓ Verification Check:** Confirm `Welcome To Microsoft Graph!` appears in the terminal with no error messages.

### Step 5: Generate and Export the Combined CSV
Run the following script to retrieve all users, query their assigned groups, and export a unified UTF-8 CSV report to `C:\temp\EntraID_Users_And_Groups_Report.csv`:

```powershell
# Ensure output folder exists
New-Item -ItemType Directory -Force -Path "C:\temp" | Out-Null

# Retrieve all users from Entra ID
$users = Get-MgUser -All -Property Id, DisplayName, UserPrincipalName, AccountEnabled, UserType, Department, JobTitle

$report = foreach ($user in $users) {
    # Get all groups the user is a member of
    $groups = Get-MgUserMemberOf -UserId $user.Id -All | Where-Object {
        $_.AdditionalProperties["@odata.type"] -eq "#microsoft.graph.group"
    }
    $groupNames = ($groups | ForEach-Object { $_.AdditionalProperties["displayName"] }) -join "; "

    [PSCustomObject]@{
        DisplayName       = $user.DisplayName
        UserPrincipalName = $user.UserPrincipalName
        AccountEnabled    = $user.AccountEnabled
        UserType          = $user.UserType
        Department        = $user.Department
        JobTitle          = $user.JobTitle
        AssignedGroups    = if ($groupNames) { $groupNames } else { "None" }
    }
}

# Export final report to CSV
$outputPath = "C:\temp\EntraID_Users_And_Groups_Report.csv"
$report | Export-Csv -Path $outputPath -NoTypeInformation -Encoding UTF8

Write-Host "Report exported successfully to: $outputPath" -ForegroundColor Green
```

> **✓ Verification Check:** Run `Invoke-Item C:\temp\EntraID_Users_And_Groups_Report.csv` to open the report in Excel and verify that each user row lists their semicolon-separated assigned groups.

---

## 📁 Sample Output Columns

| Column | Description |
| :--- | :--- |
| `DisplayName` | Full display name of the user |
| `UserPrincipalName` | User's sign-in name (e.g., `user@contoso.com`) |
| `AccountEnabled` | `TRUE` if active, `FALSE` if disabled |
| `UserType` | `Member` or `Guest` |
| `Department` | User's department attribute |
| `JobTitle` | User's job title attribute |
| `AssignedGroups` | Semicolon-separated list of assigned group names (or `None`) |

---

## 📄 Full Documentation
For annotated reference screenshots (Figures 1–5), refer to `Entra_ID_Users_And_Groups_Report-v4.docx` in this repository.

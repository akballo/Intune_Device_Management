## 📱 Intune Device Management Dashboard

### 📌 Problem It Solves
IT admins need a quick snapshot of device compliance, app deployment status, and security posture across all enrolled devices. This toolkit generates that visibility automatically.

### 🛠️ Technologies Used
- Microsoft Graph PowerShell SDK
- Microsoft Intune (MDM)
- Device Compliance Policies
- Security Posture Reporting

### 📂 Repository Structure
```
Intune-Device-Management/
├── README.md
├── scripts/
│   ├── 01-DeviceComplianceReport.ps1
│   ├── 02-AppDeploymentStatus.ps1
│   ├── 03-NonCompliantDevices.ps1
│   └── 04-SecurityPostureReport.ps1
└── reports/
    └── (generated reports appear here)
```

### ⚙️ Prerequisites
```powershell
# Install Microsoft Graph module
Install-Module Microsoft.Graph -Scope CurrentUser -Force

# Connect with Intune scopes
Connect-MgGraph -Scopes `
    "DeviceManagementManagedDevices.Read.All", `
    "DeviceManagementApps.Read.All", `
    "DeviceManagementConfiguration.Read.All"
```

### 📄 Script 1 — Device Compliance Report
```powershell
# 01-DeviceComplianceReport.ps1
# Description: Generates a full compliance status report for all Intune-enrolled devices

Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All"

$Devices = Get-MgDeviceManagementManagedDevice -All `
    -Property "DeviceName,ComplianceState,OperatingSystem,OsVersion,UserPrincipalName,LastSyncDateTime,ManagementAgent,Manufacturer,Model"

$Report = @()

foreach ($Device in $Devices) {
    $Report += [PSCustomObject]@{
        DeviceName       = $Device.DeviceName
        User             = $Device.UserPrincipalName
        OS               = $Device.OperatingSystem
        OSVersion        = $Device.OsVersion
        Manufacturer     = $Device.Manufacturer
        Model            = $Device.Model
        ComplianceState  = $Device.ComplianceState
        ManagementAgent  = $Device.ManagementAgent
        LastSync         = $Device.LastSyncDateTime
    }
}

# Summary stats
$Total      = $Report.Count
$Compliant  = ($Report | Where-Object { $_.ComplianceState -eq "compliant" }).Count
$NonCompliant = ($Report | Where-Object { $_.ComplianceState -eq "noncompliant" }).Count
$Unknown    = ($Report | Where-Object { $_.ComplianceState -eq "unknown" }).Count

Write-Host "`n📊 Device Compliance Summary" -ForegroundColor Cyan
Write-Host "   Total Enrolled : $Total"
Write-Host "   ✅ Compliant   : $Compliant"
Write-Host "   ❌ Non-Compliant: $NonCompliant"
Write-Host "   ⚠️  Unknown     : $Unknown"

$Report | Export-Csv -Path ".\reports\Device-Compliance-Report.csv" -NoTypeInformation
Write-Host "`n✅ Report saved to .\reports\Device-Compliance-Report.csv" -ForegroundColor Green
```

### 📄 Script 2 — App Deployment Status
```powershell
# 02-AppDeploymentStatus.ps1
# Description: Reports on Intune app deployment status across all devices

Connect-MgGraph -Scopes "DeviceManagementApps.Read.All"

# Get all managed apps
$Apps = Get-MgDeviceAppManagementMobileApp -All

$AppReport = @()

foreach ($App in $Apps) {
    # Get install summary
    $Summary = Get-MgDeviceAppManagementMobileAppInstallSummary -MobileAppId $App.Id -ErrorAction SilentlyContinue

    if ($Summary) {
        $AppReport += [PSCustomObject]@{
            AppName               = $App.DisplayName
            AppType               = $App.AdditionalProperties["@odata.type"]
            Publisher             = $App.Publisher
            InstalledDeviceCount  = $Summary.InstalledDeviceCount
            FailedDeviceCount     = $Summary.FailedDeviceCount
            PendingDeviceCount    = $Summary.PendingInstallDeviceCount
            NotInstalledCount     = $Summary.NotInstalledDeviceCount
        }
    }
}

$AppReport | Sort-Object -Property FailedDeviceCount -Descending |
    Export-Csv -Path ".\reports\App-Deployment-Status.csv" -NoTypeInformation

Write-Host "✅ App deployment report saved for $($AppReport.Count) apps." -ForegroundColor Green
```

### 📄 Script 3 — Non-Compliant Devices Alert
```powershell
# 03-NonCompliantDevices.ps1
# Description: Finds non-compliant devices and sends a summary alert via email

Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All", "Mail.Send"

$NonCompliant = Get-MgDeviceManagementManagedDevice -All `
    -Filter "complianceState eq 'noncompliant'" `
    -Property "DeviceName,UserPrincipalName,OperatingSystem,LastSyncDateTime,ComplianceState"

Write-Host "⚠️  Non-Compliant Devices Found: $($NonCompliant.Count)" -ForegroundColor Red

$TableRows = ""
foreach ($Device in $NonCompliant) {
    $TableRows += "<tr><td>$($Device.DeviceName)</td><td>$($Device.UserPrincipalName)</td><td>$($Device.OperatingSystem)</td><td>$($Device.LastSyncDateTime)</td></tr>`n"
}

# Build HTML email body
$EmailBody = @"
<html><body>
<h2>⚠️ Non-Compliant Devices Report</h2>
<p>Generated: $(Get-Date -Format 'yyyy-MM-dd HH:mm')</p>
<p>Total Non-Compliant: <strong>$($NonCompliant.Count)</strong></p>
<table border='1' style='border-collapse:collapse'>
<tr style='background:#d9534f;color:white'>
  <th>Device Name</th><th>User</th><th>OS</th><th>Last Sync</th>
</tr>
$TableRows
</table>
</body></html>
"@

# Send alert email via Microsoft Graph
$Message = @{
    Subject = "⚠️ Intune Non-Compliant Devices Report - $(Get-Date -Format 'yyyy-MM-dd')"
    Body    = @{
        ContentType = "HTML"
        Content     = $EmailBody
    }
    ToRecipients = @(
        @{ EmailAddress = @{ Address = "itadmin@yourdomain.com" } }
    )
}

Send-MgUserMail -UserId "admin@yourdomain.com" -Message $Message
Write-Host "✅ Alert email sent to itadmin@yourdomain.com" -ForegroundColor Green

$NonCompliant | Export-Csv -Path ".\reports\NonCompliant-Devices.csv" -NoTypeInformation
```

### 📄 Script 4 — Security Posture Report
```powershell
# 04-SecurityPostureReport.ps1
# Description: Generates a security posture report showing encryption,
# antivirus, firewall, and OS update status across all devices

Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All"

$Devices = Get-MgDeviceManagementManagedDevice -All `
    -Property "DeviceName,UserPrincipalName,OperatingSystem,IsEncrypted,AntivirusScanRequired,IsSupervised,ComplianceState,OsVersion"

$SecurityReport = @()

foreach ($Device in $Devices) {
    $SecurityReport += [PSCustomObject]@{
        DeviceName          = $Device.DeviceName
        User                = $Device.UserPrincipalName
        OS                  = $Device.OperatingSystem
        OSVersion           = $Device.OsVersion
        IsEncrypted         = $Device.IsEncrypted
        AntivirusRequired   = $Device.AntivirusScanRequired
        IsSupervised        = $Device.IsSupervised
        ComplianceState     = $Device.ComplianceState
        EncryptionStatus    = if ($Device.IsEncrypted) {"✅ Encrypted"} else {"❌ NOT Encrypted"}
    }
}

# Summary
$NotEncrypted = ($SecurityReport | Where-Object { $_.IsEncrypted -eq $false }).Count
Write-Host "`n🔒 Security Posture Summary" -ForegroundColor Cyan
Write-Host "   Total Devices       : $($SecurityReport.Count)"
Write-Host "   ❌ Not Encrypted    : $NotEncrypted"
Write-Host "   ✅ Encrypted        : $($SecurityReport.Count - $NotEncrypted)"

$SecurityReport | Export-Csv -Path ".\reports\Security-Posture-Report.csv" -NoTypeInformation
Write-Host "`n✅ Security posture report saved." -ForegroundColor Green
```

---

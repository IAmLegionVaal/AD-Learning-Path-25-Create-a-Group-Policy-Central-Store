# AD Learning Path 25 — Create a Group Policy Central Store

## Objective
Create the SYSVOL `PolicyDefinitions` central store and populate it with a controlled ADMX/ADML baseline so all administrators use the same templates.

## Prerequisites
- Healthy SYSVOL and DFS Replication
- Approved templates matching managed OS versions
- Backup of any existing Central Store
- Change record

## Setup
1. Check whether `\\corp.lab\SYSVOL\corp.lab\Policies\PolicyDefinitions` exists.
2. Record the source workstation OS/build and vendor-template versions.
3. Create the Central Store when absent.
4. Copy approved ADMX files and the matching language ADML folder.
5. Open GPMC and confirm policy editors use the Central Store.
6. Validate SYSVOL health and replication before continuing.

```powershell
$CentralStore = '\\corp.lab\SYSVOL\corp.lab\Policies\PolicyDefinitions'
$LocalStore = "$env:WINDIR\PolicyDefinitions"
if (-not (Test-Path $CentralStore)) {
    New-Item -Path $CentralStore -ItemType Directory -Force | Out-Null
}
robocopy.exe $LocalStore $CentralStore *.admx /R:2 /W:2
robocopy.exe "$LocalStore\en-US" "$CentralStore\en-US" *.adml /E /R:2 /W:2
```

## Validation
```powershell
Get-ChildItem $CentralStore -Filter *.admx | Measure-Object
Get-ChildItem "$CentralStore\en-US" -Filter *.adml | Measure-Object
dcdiag.exe /test:sysvolcheck /test:advertising
```

## Evidence
Store the Central Store inventory, template source/build, GPMC Central Store indicator, SYSVOL health, change notes, errors/remediation, and final result under `evidence/`.

## Troubleshooting
- Missing policy text: install the matching language ADML file.
- Conflicting settings: back up and remove obsolete or duplicate templates.
- Replication delay: validate DFSR rather than copying different versions to each DC.

## Security notes
Central Store write access is privileged. Validate third-party templates and back up the existing store before replacement.

## Cleanup
Restore the previous Central Store backup if validation fails. Do not delete a working store while administrators depend on it.

## References
- Microsoft Learn: Create and manage the Central Store
- Microsoft Learn: Administrative Templates

## Next activity
`AD-Learning-Path-26-Create-and-Link-the-First-GPO`

# Example

The following sections give you a brief overview about basic use case scenarios.

## Consulting

### As a consultant, I want to...

## Development

### As a developer, I want to find the display name of an attribute, using its logical name

```powershell
Get-ChildItem -Path CRMLocal:\OrganizationName\Entities\account\Fields | Where-Object { $_.LogicalName -eq "name" }
```

### As a developer, I want to find out, whether an attribute already appears on a specific form

```powershell
Get-ChildItem -Path CRMLocal:\OrganizationName\Entities\account\Fields | Where-Object { $_.LogicalName -eq "name" }
```

## Staging

## Quality Assurance

## Maintenance
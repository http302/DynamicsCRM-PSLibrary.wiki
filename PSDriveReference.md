# CRM PSDrive Reference

The "CRM PSProvider" lets you create CRM PSDrives, which can be used to navigate within Microsoft Dynamics CRM.

## CRM PSDrive

The CRM PSDrive can be created by calling the PowerShell cmdlet ```New-PSDrive``` with proper ```-DynamicParameters```.
For simplicity, the library contains a PowerShell script file (```.ps1```), which does this for you.

## Configuration

The CRM PSDrive requires some Dynamics CRM connection information:

- Discovery service URL and credentials,
- Organization(s) URL and credentials.

You can find this information in CRM, under the settings, on the developer resources page.

### Connections.json

```json
[
    {
        "Name": "My CRM Deployment",
        "Url": "https://disco.crm4.dynamics.com",
        "UserName": "administrator@mycompany.com",
        "Password": "password",
        "Organizations": [

        ]
    },
    {
        "Name": "My CRM Deployment",
        "Url": "https://disco.crm4.dynamics.com",
        "UserName": "administrator@mycompany.com",
        "Password": "password",
        "Organizations": [

        ]
    }
]
```

### Connections.json.schema

...

## Initialize the PSProvider and CRM PSDrive(s)

Call the InitializeProvider.ps1 by passing the connection file path to the script. The parameter is mandatory.
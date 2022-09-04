# InvokePowerShellScript

## SYNOPSIS
Executes PowerShell script from the playbook. 

## SYNTAX

```yaml
  - ActionType: InvokePowerShellScript
    ActionDescription:
    Script: 
    ScriptArguments:
    PowerShellArguments:
    Credentials: 
    WorkingDirectory: 
    PowerShellExecutable: 
    OutBuffer: 
    ErrBuffer: 
    ExactVariableCheck:
    CheckScriptArgumentsForVariables:
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: InvokePowerShellScript
    ActionDescription: Executes specified powershell code
    Script: |
        # Get arguments
        $arg1 = $args[0]
        $arg2 = $args[1]

        # Empty file
        "" | Out-File -Force -FilePath "D:\test.txt"

        # Write data to file
        "First line" | Out-File -Force -FilePath "D:\test.txt" -Append
        "Argument 1: $arg1" | Out-File -Force -FilePath "D:\test.txt" -Append
        "Argument 2: $arg2" | Out-File -Force -FilePath "D:\test.txt" -Append
    ScriptArguments: [ "argument 1 data", "argument 2 data" ]
    PowerShellArguments: -NoLogo
    Credentials: [ "domain.lan", "admin", "password" ]
    WorkingDirectory: C:\Windows\System32
    PowerShellExecutable: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
    OutBuffer: $var1
    ErrBuffer: $var2
    ExactVariableCheck: false
    CheckScriptArgumentsForVariables: false
```

### EXAMPLE 2

```yaml
  - ActionType: InvokePowerShellScript
    Script: Start-Service clussvc
```

### EXAMPLE 3

```yaml
  - ActionType: InvokePowerShellScript
    Script: Write-Host "data"
    PowerShellArguments: -NoLogo
    OutBuffer: $var1
```

### EXAMPLE 4

```yaml
  - ActionType: InvokePowerShellScript
    ActionDescription: Executes specified PowerShell code in PowerShell 7
    Script: Write-Host "data"
    PowerShellArguments: -NoLogo
    WorkingDirectory: C:\temp
    PowerShellExecutable: C:\Program Files\PowerShell\7\pwsh.exe
    OutBuffer: $var1
    ErrBuffer: $var2
```

## PARAMETERS

### ActionType
This parameter specifies action name. _InvokePowerShellScript_ value is required for this action to be executed.

```yaml
Required: true
Default Value: InvokePowerShellScript
Accepted Value: InvokePowerShellScript
Accepted Value Type: string
Accepts Variables: false
```

### ActionDescription
This parameter specifies description of the action.

```yaml
Required: false
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: false
```

### Script
This parameter specifies Script which should be executed.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: false
```

### ScriptArguments
This parameter specifies arguments which should be sent to script.

```yaml
Required: false
Default Value: empty
Accepted Value: array of strings
Accepted Value Type: array of strings
Accepts Variables: if CheckScriptArgumentsForVariables value is true
```

### PowerShellArguments
This parameter specifies arguments sent to PowerShell. Read [more](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_powershell_exe?view=powershell-5.1).

```yaml
Required: false
Default Value: empty
Accepted Value: string
Accepted Value Type: string
Accepts Variables: true
```

### Credentials
This parameter specifies Credentials using which start PowerShell.

```yaml
Required: false
Default Value: empty
Accepted Value: Array of parameters: [ "domain.lan", "login", "password" ]
Accepted Value Type: Array of parameters
Accepts Variables: false
```

### WorkingDirectory
This parameter specifies PowerShell working directory. Equivalent with PowerShell cmdlet [Set-Location](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-location).

```yaml
Required: false
Default Value: %OS_DRIVE%:\Windows\System32
Accepted Value: string path
Accepted Value Type: string
Accepts Variables: true
```

### PowerShellExecutable
This parameter specifies PowerShell executable path.

```yaml
Required: false
Default Value: %OS_DRIVE%:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
Accepted Value: string path
Accepted Value Type: string
Accepts Variables: true
```

### OutBuffer
This parameter gets output buffer of the PowerShell execution. Can be used to set output value to variable.

```yaml
Required: false
Default Value: none
Accepted Value: variable
Accepted Value Type: string
Accepts Variables: true
```

### ErrBuffer
This parameter gets output error buffer of the PowerShell execution. Can be used to set output value to variable.

```yaml
Required: false
Default Value: none
Accepted Value: variable
Accepted Value Type: string
Accepts Variables: true
```

### ExactVariableCheck
This parameter specifies how to check YAML file variables specified in other parameters. If value is:
- _true_ - variable value will be set when it is a separated word. Example: $var1$var2 will not be considered as $var1 and $var2.
- _false_ - variable value will be set even if it is not separated word . Example: $var1$var2 will be considered as $var1 and $var2.

```yaml
Required: false
Default Value: none
Accepted Value: true\false
Accepted Value Type: boolean
Accepts Variables: false
```

### CheckScriptArgumentsForVariables
This parameter specifies how to check YAML file variables specified in the Variables parameter. If value is:
- _true_ - variable value will be set when it is a separated word. Example: $var1$var2 will not be considered as $var1 and $var2.
- _false_ - variable value will be set even if it is not separated word . Example: $var1$var2 will be considered as $var1 and $var2.

```yaml
Required: false
Default Value: none
Accepted Value: true\false
Accepted Value Type: boolean
Accepts Variables: false
```

## NOTES


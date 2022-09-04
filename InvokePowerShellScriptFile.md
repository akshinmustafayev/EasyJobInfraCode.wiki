# InvokePowerShellScriptFile

## SYNOPSIS
Executes PowerShell script file. 

## SYNTAX

```yaml
  - ActionType: InvokePowerShellScriptFile
    ActionDescription:
    FileName: 
    FileArguments:
    PowerShellArguments: 
    Credentials:
    WorkingDirectory: 
    PowerShellExecutable: 
    OutBuffer: 
    ErrBuffer: 
    ExactVariableCheck:
    CheckFileArgumentsForVariables: 
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: InvokePowerShellScriptFile
    ActionDescription: Execute PowerShell script file
    FileName: D:\1.ps1
    FileArguments: [ "argument 1", "argument 2" ]
    PowerShellArguments: -NoLogo
    Credentials: [ "domain.lan", "admin", "password" ]
    WorkingDirectory: C:\Windows\System32
    PowerShellExecutable: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
    OutBuffer: $var1
    ErrBuffer: $var2
    ExactVariableCheck: false
    CheckFileArgumentsForVariables: false
```

### EXAMPLE 2

```yaml
  - ActionType: InvokePowerShellScriptFile
    FileName: D:\1.ps1
```

### EXAMPLE 3

```yaml
  - ActionType: InvokePowerShellScriptFile
    ActionDescription: Execute PowerShell script file
    FileName: D:\1.ps1
    FileArguments: [ "argument 1", "argument 2" ]
    OutBuffer: $var1
```

### EXAMPLE 4

```yaml
  - ActionType: InvokePowerShellScriptFile
    ActionDescription: Execute PowerShell script file
    FileName: D:\1.ps1
    PowerShellArguments: -NoLogo
```

## PARAMETERS

### ActionType
This parameter specifies action name. _InvokePowerShellScriptFile_ value is required for this action to be executed.

```yaml
Required: true
Default Value: InvokePowerShellScriptFile
Accepted Value: InvokePowerShellScriptFile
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

### FileName
This parameter specifies absolute path to file which should be executed.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: true
```

### FileArguments
This parameter specifies arguments which should be sent to script file.

```yaml
Required: false
Default Value: empty
Accepted Value: array of strings
Accepted Value Type: array of strings
Accepts Variables: if CheckFileArgumentsForVariables value is true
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

### CheckFileArgumentsForVariables
This parameter specifies how to check YAML file variables specified in the FileArguments parameter. If value is:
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


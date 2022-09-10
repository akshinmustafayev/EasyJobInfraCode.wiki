# RunExecutable

## SYNOPSIS
Executes application executable file. 

## SYNTAX

```yaml
  - ActionType: RunExecutable
    ActionDescription: 
    Executable: 
    Arguments: 
    Credentials:
    WorkingDirectory: 
    OutBuffer: 
    ErrBuffer:
    ExactVariableCheck:
    CheckArgumentsForVariables:
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: RunExecutable
    ActionDescription: Executes specified executable
    Executable: D:\myapp\bin\app.exe
    Arguments: [ "some argument 1", "some argument 2" ]
    Credentials: [ "domain.lan", "login", "password" ]
    WorkingDirectory: C:\Windows\System32
    OutBuffer: $var1
    ErrBuffer: $var2
    ExactVariableCheck: false
    CheckArgumentsForVariables: false
```

### EXAMPLE 2

```yaml
  - ActionType: RunExecutable
    Executable: D:\myapp\bin\app.exe
```

### EXAMPLE 3

```yaml
  - ActionType: RunExecutable
    ActionDescription: Executes specified executable
    Executable: D:\myapp\bin\app.exe
    Arguments: [ "some argument 1", "some argument 2" ]
    OutBuffer: $var1
    ErrBuffer: $var2
```

### EXAMPLE 4

```yaml
  - ActionType: RunExecutable
    ActionDescription: Executes specified executable
    Executable: $myappExecutablePath
    Arguments: [ $arg1, $arg2 ]
    Credentials: [ "domain.lan", "login", "password" ]
    WorkingDirectory: $myapLocationPath
    OutBuffer: $var1
    ErrBuffer: $var2
```

## PARAMETERS

### ActionType
This parameter specifies action name. _RunExecutable_ value is required for this action to be executed.

```yaml
Required: true
Default Value: RunExecutable
Accepted Value: RunExecutable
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

### Executable
This parameter specifies absolute path to executable file which should be executed.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: true
```

### Arguments
This parameter specifies arguments which should be sent to executable file.

```yaml
Required: false
Default Value: empty
Accepted Value: array of strings
Accepted Value Type: array of strings
Accepts Variables: if CheckArgumentsForVariables value is true
```

### Credentials
This parameter specifies Credentials using which start executable file.

```yaml
Required: false
Default Value: empty
Accepted Value: Array of parameters: [ "domain.lan", "login", "password" ]
Accepted Value Type: Array of parameters
Accepts Variables: false
```

### WorkingDirectory
This parameter specifies executable working directory. 

```yaml
Required: false
Default Value: %OS_DRIVE%:\Windows\System32
Accepted Value: string path
Accepted Value Type: string
Accepts Variables: true
```

### OutBuffer
This parameter gets output buffer of the executable execution. Can be used to set output value to variable.

```yaml
Required: false
Default Value: none
Accepted Value: variable
Accepted Value Type: string
Accepts Variables: true
```

### ErrBuffer
This parameter gets output error buffer of the executable execution. Can be used to set output value to variable.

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

### CheckArgumentsForVariables
This parameter specifies how to check YAML file variables specified in the Arguments parameter. If value is:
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


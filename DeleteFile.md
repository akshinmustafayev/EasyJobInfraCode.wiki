# DeleteFile

## SYNOPSIS
Deletes specified file in a given directory.

## SYNTAX

```yaml
  - ActionType: DeleteFile
    ActionDescription:
    FileName:
    ExactVariableCheck:
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: DeleteFile
    ActionDescription: Deletes log file
    FileName: D:\log.txt
    ExactVariableCheck: false
```

### EXAMPLE 2

```yaml
  - ActionType: DeleteFile
    FileName: D:\log.txt
```

### EXAMPLE 3

```yaml
  - ActionType: DeleteFile
    FileName: $deleteFileVar
```

## PARAMETERS

### ActionType
This parameter specifies action name. _DeleteFile_ value is required for this action to be executed.

```yaml
Required: true
Default Value: DeleteFile
Accepted Value: DeleteFile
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
This parameter specifies absolute path to file which should be deleted.

```yaml
Required: true
Default Value: none
Accepted Value: any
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

## NOTES


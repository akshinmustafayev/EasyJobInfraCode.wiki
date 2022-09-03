# CopyFile

## SYNOPSIS
Copies specified file to new a directory

## SYNTAX

```yaml
  - ActionType: CopyFile
    ActionDescription: 
    FileSource: 
    FileDestination: 
    Overwrite: 
    ExactVariableCheck: 
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: CopyFile
    ActionDescription: Copy user file to new directory
    FileSource: D:\1.txt
    FileDestination: D:\new\path\2.txt
    Overwrite: false
    ExactVariableCheck: false
```

### EXAMPLE 2

```yaml
  - ActionType: CopyFile
    FileSource: D:\1.txt
    FileDestination: D:\new\path\2.txt
```

### EXAMPLE 3

```yaml
  - ActionType: CopyFile
    FileSource: D:\1.txt
    FileDestination: D:\new\path\2.txt
    Overwrite: true
```

### EXAMPLE 4

```yaml
  - ActionType: CopyFile
    FileSource: $varFile1
    FileDestination: $varFile1Dest
    Overwrite: $varFile1OverWrite
```

## PARAMETERS

### ActionType
This parameter specifies action name. _CopyFile_ value is required for this action to be executed.

```yaml
Required: true
Default Value: CopyFile
Accepted Value: CopyFile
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

### FileSource
This parameter specifies absolute path to file which should be copied.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: true
```

### FileDestination
This parameter specifies absolute path to where file should be copied.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: true
```

### Overwrite
This parameter specifies if file should be overwritten in the destination path if it already exists there.

```yaml
Required: false
Default Value: false
Accepted Value: true\false
Accepted Value Type: boolean
Accepts Variables: true
```

### ExactVariableCheck
This parameter specifies how to check YAML file variables specified in the FolderName value. If value is:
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


# CleanFolderContents

## SYNOPSIS
Cleans contents of the specified folder

## SYNTAX

```yaml
  - ActionType: CleanFolderContents
    ActionDescription: 
    FolderName: 
    ExactVariableCheck: 
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: CleanFolderContents
    ActionDescription: Cleans all files and folders in the specified directory
    FolderName: D:\somefolder1
    ExactVariableCheck: false
```

### EXAMPLE 2

```yaml
  - ActionType: CleanFolderContents
    FolderName: D:\somefolder2
```

## PARAMETERS

### ActionType
This parameter specifies action name. _CleanFolderContents_ value is required for this action to be executed.

```yaml
Required: true
Default Value: CleanFolderContents
Accepted Value: CleanFolderContents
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

### FolderName
This parameter specifies absolute path to folder which should be cleaned.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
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


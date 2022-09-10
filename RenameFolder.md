# RenameFolder

## SYNOPSIS
Renames specified folder.

## SYNTAX

```yaml
  - ActionType: RenameFolder
    ActionDescription:
    FolderName: 
    NewFolderName:
    ExactVariableCheck:
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: RenameFolder
    ActionDescription: Renames folder
    FolderName: D:\somefolder1
    NewFolderName: D:\somefolder2
    ExactVariableCheck: false
```

### EXAMPLE 2

```yaml
  - ActionType: RenameFolder
    FolderName: D:\somefolder1
    NewFolderName: D:\somefolder2
```

### EXAMPLE 3

```yaml
  - ActionType: RenameFolder
    FolderName: $folderName
    NewFolderName: $newName
```

## PARAMETERS

### ActionType
This parameter specifies action name. _RenameFolder_ value is required for this action to be executed.

```yaml
Required: true
Default Value: RenameFolder
Accepted Value: RenameFolder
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
This parameter specifies absolute path to folder which should be renamed.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: true
```

### NewFolderName
This parameter specifies absolute path to folder which should be renamed to.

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


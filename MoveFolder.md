# MoveFolder

## SYNOPSIS
Moves folder and its contents to the specified destination.

## SYNTAX

```yaml
  - ActionType: MoveFolder
    ActionDescription: 
    FolderSource: 
    FolderDestination:
    ExactVariableCheck: 
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: MoveFolder
    ActionDescription: Moves HR dept files to archive
    FolderSource: D:\FILESERER\HR\Video
    FolderDestination: E:\ARCHIVE\HR\Video
    ExactVariableCheck: false
```

### EXAMPLE 2

```yaml
  - ActionType: MoveFolder
    FolderSource: D:\FILESERER\HR\Video
    FolderDestination: E:\ARCHIVE\HR\Video
```

### EXAMPLE 3

```yaml
  - ActionType: MoveFolder
    FolderSource: $sourceFolder
    FolderDestination: $destFolder
```


## PARAMETERS

### ActionType
This parameter specifies action name. _MoveFolder_ value is required for this action to be executed.

```yaml
Required: true
Default Value: MoveFolder
Accepted Value: MoveFolder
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

### FolderSource
This parameter specifies absolute path to folder which should be moved.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: true
```

### FolderDestination
This parameter specifies absolute path to folder where data should be moved to.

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


# CopyFolder

## SYNOPSIS
Copy folder and its contents to the specified destination

## SYNTAX

```yaml
  - ActionType: CopyFolder
    ActionDescription:
    FolderSource:
    FolderDestination:
    Overwrite:
    ExactVariableCheck: 
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: CopyFolder
    ActionDescription: Copiy HR dept folder
    FolderSource: \\filesrv01\HR\
    FolderDestination: \\backupsrv\backups$\HR
    Overwrite: true
    ExactVariableCheck: false
```

### EXAMPLE 2

```yaml
  - ActionType: CopyFolder
    FolderSource: \\filesrv01\HR\
    FolderDestination: \\backupsrv\backups$\HR
```

### EXAMPLE 3

```yaml
  - ActionType: CopyFolder
    FolderSource: \\filesrv01\HR\
    FolderDestination: \\backupsrv\backups$\HR
    Overwrite: true
```

## PARAMETERS

### ActionType
This parameter specifies action name. _CopyFolder_ value is required for this action to be executed.

```yaml
Required: true
Default Value: CopyFolder
Accepted Value: string
```

### ActionDescription
This parameter specifies description of the action.

```yaml
Required: false
Default Value: none
Accepted Value: string
```

### FolderSource
This parameter specifies absolute path to folder which should be copied.

```yaml
Required: true
Default Value: none
Accepted Value: string
```

### FolderDestination
This parameter specifies absolute path to folder where data should be copied to.

```yaml
Required: true
Default Value: none
Accepted Value: string
```

### Overwrite
This parameter specifies content in the destination folder should be overwritten if it already exists there.

```yaml
Required: true
Default Value: false
Accepted Value: boolean
```

### ExactVariableCheck
This parameter specifies how to check YAML file variables specified in the FolderName value. If value is:
- _true_ - variable value will be set when it is a separated word. Example: $var1$var2 will not be considered as $var1 and $var2.
- _false_ - variable value will be set even if it is not separated word . Example: $var1$var2 will be considered as $var1 and $var2.

```yaml
Required: false
Default Value: none
Accepted Value: boolean
```

## NOTES


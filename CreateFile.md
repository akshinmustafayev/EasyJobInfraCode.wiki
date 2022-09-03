# CreateFile

## SYNOPSIS
Creates text file with the specified content in the given directory

## SYNTAX

```yaml
  - ActionType: CreateFile
    ActionDescription: 
    Name: 
    Content: 
    Encoding: 
    Append: 
    ExactVariableCheck:
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: CreateFile
    ActionDescription: Create a Readme file
    Name: D:\new_file.txt
    Content: "This is a README file \n
    Some useful information \n
    Second information on the second line"
    Encoding: ASCII
    Append: true
    ExactVariableCheck: false
```

### EXAMPLE 2

```yaml
  - ActionType: CreateFile
    Name: D:\new_file.txt
    Content: Hello
```

### EXAMPLE 3

```yaml
  - ActionType: CreateFile
    Name: D:\new_file.txt
    Content: some text
    Encoding: UTF8
    Append: false
```

## PARAMETERS

### ActionType
This parameter specifies action name. _CreateFile_ value is required for this action to be executed.

```yaml
Required: true
Default Value: CopyFile
Accepted Value: string
Accepts Variables: false
```

### ActionDescription
This parameter specifies description of the action.

```yaml
Required: false
Default Value: none
Accepted Value: string
```

### FileSource
This parameter specifies absolute path to file which should be copied.

```yaml
Required: true
Default Value: none
Accepted Value: string
```

### FileDestination
This parameter specifies absolute path to where file should be copied.

```yaml
Required: true
Default Value: none
Accepted Value: string
```

### Overwrite
This parameter specifies if file should be overwritten in the destination path if it already exists there.

```yaml
Required: false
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


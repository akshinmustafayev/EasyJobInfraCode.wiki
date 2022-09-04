# Debug

## SYNOPSIS
Outputs given text to console or file. Can be useful during testing and logging.

## SYNTAX

```yaml
  - ActionType: Debug
    ActionDescription:
    Destination:
    File:
    Append: 
    Message: 
    Encoding: 
    ExactVariableCheck: 
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: Debug
    ActionDescription: Show variable value to console
    Destination: console
    Message: $var1
```

### EXAMPLE 2

```yaml
  - ActionType: Debug
    ActionDescription: Writes variable value to log file
    Destination: file
    File: D:\log.txt
    Append: true
    Message: $var2
    Encoding: UTF8
    ExactVariableCheck: false
```

### EXAMPLE 3

```yaml
  - ActionType: Debug
    Destination: file
    File: D:\log.txt
    Message: $var2
```

## PARAMETERS

### ActionType
This parameter specifies action name. _Debug_ value is required for this action to be executed.

```yaml
Required: true
Default Value: Debug
Accepted Value: Debug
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

### Destination
This parameter specifies Destination of the debug message. "console" or "file" must be specified. 
If:
* console - parameter Message is mandatory; File, Append, Encoding - not necessary; ActionDescription, ExactVariableCheck - are optional.
* file - parameters File, Message are mandatory; Append, Encoding; ActionDescription, ExactVariableCheck - are optional.

```yaml
Required: false
Default Value: console
Accepted Value: console\file
Accepted Value Type: string
Accepts Variables: true
```

### File
This parameter specifies absolute file path where to write Debug message.

```yaml
Required: false. true if Destination is "file"
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: true
```

### Append
This parameter specifies if to append Message at the end of the file.

```yaml
Required: false
Default Value: true
Accepted Value: true\false
Accepted Value Type: boolean
Accepts Variables: true
```

### Message
This parameter specifies Debug message.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: true
```

### Encoding
This parameter specifies Encoding of the File if "file" Destination type specified.

```yaml
Required: false
Default Value: ASCII
Accepted Value: ASCII, UTF8, UTF32, Latin1, BigEndianUnicode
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


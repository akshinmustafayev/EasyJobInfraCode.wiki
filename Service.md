# Service

## SYNOPSIS
Performs actions with the service. 

## SYNTAX

```yaml
  - ActionType: Service
    ActionDescription:
    Name: service name
    Action: 
    Command: 
    ExactVariableCheck: 
```

## EXAMPLES

### EXAMPLE 1

```yaml
  - ActionType: Service
    ActionDescription: Restart windows update service
    Name: wuauserv
    Action: Restart
```

### EXAMPLE 2

```yaml
  - ActionType: Service
    Name: wuauserv
    Action: Stop
```

### EXAMPLE 3

```yaml
  - ActionType: Service
    ActionDescription: Sends command to my custom service
    Name: myService
    Action: Executecommand
    Command: 128
```

### EXAMPLE 4

```yaml
  - ActionType: Service
    ActionDescription: Sends command to my custom service
    Name: $serviceName
    Action: ExecuteCommand
    Command: 128
```

## PARAMETERS

### ActionType
This parameter specifies action name. _Service_ value is required for this action to be executed.

```yaml
Required: true
Default Value: Service
Accepted Value: Service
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

### Name
This parameter specifies the name of the service.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: true
```

### Action
This parameter specifies action to execute on the service. Possible values: Start, Stop, Restart, Pause, Continue, ExecuteCommand

```yaml
Required: true
Default Value: none
Accepted Value: Start, Stop, Restart, Pause, Continue, ExecuteCommand
Accepted Value Type: string
Accepts Variables: true
```

### Command
This parameter specifies command number which should be sent to service. 

```yaml
Required: true if ExecuteCommand action specified
Default Value: 128
Accepted Value: number between 128 - 256
Accepted Value Type: integer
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


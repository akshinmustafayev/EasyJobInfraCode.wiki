Playbook is a _.yaml_ file which contains actions to execute.

Example:
```yaml
Name: Automation Workflow 1
Description: Testing variable assignments
Author: Akshin Mustafayev
Url: https://akshinmustafayev.com
Version: 1.0
Copyrigth: Akshin Mustafayev
Variables: [ "$var1", "$var2" ]
Steps:
  - ActionType: SetVariableValue
    ActionDescription: Sets value to variables var1 and var2
    Variable: $var1, $var2
    Value: some value
    ExactVariableCheckFromValue: false

  - ActionType: Debug
    ActionDescription: Shows value of var1 to console
    Destination: console
    Message: $var1

  - ActionType: Debug
    ActionDescription: Shows value of var2 to console
    Destination: console
    Message: $var2
```

Playbook starts with the following parameters:

```yaml
Name: 
Description: 
Author: 
Url: 
Version: 
Copyright: 
Variables: 
Steps:
```

## PARAMETERS

### Name
This parameter specifies Name of playbook.

```yaml
Required: true
Default Value: none
Accepted Value: any
Accepted Value Type: string
Accepts Variables: false
```

### Description
This parameter specifies Description of playbook.

```yaml
Required: false
Default Value: empty
Accepted Value: any
Accepted Value Type: string
Accepts Variables: false
```

### Author
This parameter specifies Author of playbook.

```yaml
Required: false
Default Value: empty
Accepted Value: any
Accepted Value Type: string
Accepts Variables: false
```

### Url
This parameter specifies Url of a website of the author.

```yaml
Required: false
Default Value: empty
Accepted Value: any
Accepted Value Type: string
Accepts Variables: false
```

### Version
This parameter specifies Version of a playbook.

```yaml
Required: false
Default Value: 1.0
Accepted Value: any
Accepted Value Type: string
Accepts Variables: false
```

### Copyright
This parameter specifies Copyright of a playbook.

```yaml
Required: false
Default Value: empty
Accepted Value: any
Accepted Value Type: string
Accepts Variables: false
```

### Variables
This parameter specifies Variables defined in playbook, values of which can be assigned\used in other steps. Each variable must start with $ character, otherwise it will be ignored.

```yaml
Required: false
Default Value: empty
Accepted Value: array of the strings starting with $ character
Accepted Value Type: array string
Accepts Variables: false
```

### Steps
This parameter specifies array of Steps to perform.

```yaml
Required: true
Default Value: empty
Accepted Value: array of actions
Accepted Value Type: array of actions
Accepts Variables: true
```
# Welcome to the EasyJobInfraCode wiki!

## :loudspeaker: Get started
To use EJIC:
- Download and install .Net 6 runtime
- Download the latest release and extract files to the desired directory

## :keyboard: Usage
EJIC works with __.yaml__ playbooks. To read more about structure of playbooks read [Playbook](../wiki/Playbook) wiki documentation first.

The list of available actions in playbook and their documentation is listed below:
- [CleanFolderContents](../wiki/CleanFolderContents) - Cleans all files and folders in the specified directory
- [CopyFile](../wiki/CopyFile) - Copies specified file to a new directory
- [CopyFolder](../wiki/CopyFolder) - Copies specified folder to a new directory
- [CreateFile](../wiki/CreateFile) - Creates text file with the specified content in the given directory
- [Debug](../wiki/Debug) - Outputs given text to console or file
- [DeleteFile](../wiki/DeleteFile) - Deletes specified file in a given directory
- [DeleteFolder](../wiki/DeleteFolder) - Deletes specified directory
- [InvokePowerShellScript](../wiki/InvokePowerShellScript) - Executes PowerShell script from the playbook
- [InvokePowerShellScriptFile](../wiki/InvokePowerShellScriptFile) - Executes PowerShell script file
- [MoveFile](../wiki/MoveFile) - Moves specified file to a new directory
- [MoveFolder](../wiki/MoveFolder) - Moves folder and its contents to the specified destination
- [ReadFile](../wiki/ReadFile) - Read specified file to memory and set data to variable
- [RenameFile](../wiki/RenameFile) - Renames specified file
- [RenameFolder](../wiki/RenameFolder) - Renames specified folder
- [RunExecutable](../wiki/RunExecutable) - Executes application executable file
- [Service](../wiki/Service) - Performs actions with the service
- [SetVariableValue](../wiki/SetVariableValue) - Sets value to variable
- [Wait](../wiki/Wait) - Pauses process for the specified seconds
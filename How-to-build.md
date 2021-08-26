You wanna help or just wanna build it yourself? Great!

Here's how to do it

## Prerequisites
- Make sure you have maven installed (most IDEs support it in some way but you can also use the command-line/powershell/shell)
- Make sure you have Java16 installed and enabled for the project (IDE) or as your standard version in your shell
- Use the install_dependencies script to install spigot-dependencies
    - .sh for Linux and Mac
    - .ps1 for Windows (Right click - Run in PowerShell)

## Building (if not done by your IDE)
1. Open your command-line of choice in the MyPet-Folder
1. Execute `mvn clean install` - This will build all modules and pack them

## For Devs
If you only changed code in the 1_17_R1 module you can just run: `mvn clean package -rf :mypet-compat-v1_17_R1` to only build the 1.17 module and pack the plugin.
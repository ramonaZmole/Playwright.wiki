## Project setup

 1. Create a repository and an NUnit Project
 2. Add Microsoft.Playwright.NUnit package to your project
 3. Build the project 
 4. On your repo folder run this PowerShell command pwsh bin/Debug/netX/playwright.ps1 install
     - If pwsh is not available, you have to [install PowerShell](https://docs.microsoft.com/powershell/scripting/install/installing-powershell).


## Run tests
In order to debug the tests, you have to have the PowerShell command open in the file where the .csproj is and run the command **dotnet test**
 - the tests will run in headless mode

## Debug tests
In order to debug the tests, you have to have the PowerShell command open in the file where the .csproj is and run the command
**$env:PWDEBUG=1**
**dotnet test**


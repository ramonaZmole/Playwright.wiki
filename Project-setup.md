 1. Create a repository and an NUnit Project
 2. Add Microsoft.Playwright.NUnit package to your project
 3. Build the project 
 4. On your repo folder run this PowerShell command pwsh bin/Debug/netX/playwright.ps1 install
     - If pwsh is not available, you have to [install PowerShell](https://docs.microsoft.com/powershell/scripting/install/installing-powershell).


## Run tests
 In order to debug the tests, you have to have the PowerShell command open in the file where the .csproj is and run the command **dotnet test**
 - the tests will run in headless mode

If you don't want to run in headless mode then you have to run the command **set headed=1** and then **dotnet test**

NOTE: you can run the tests from VS also

## Debug tests
In order to debug the tests, you have to have the PowerShell command open in the file where the .csproj is and run the command
 **$env:PWDEBUG=1**

 **dotnet test**

NOTE: You can debug the tests from VS also


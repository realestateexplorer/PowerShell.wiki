hash table in powershell
***
Of course! Hash tables are one of the most fundamental and useful data structures in PowerShell. Here is a comprehensive guide, from the basics to advanced usage.

### What is a Hash Table?

A hash table (also known as a **dictionary** or an **associative array**) is a data structure that stores a collection of **key-value pairs**.

*   **Key:** A unique identifier for an item (like a word in a dictionary). Keys are typically strings but can be other data types.
*   **Value:** The data associated with that key (like the definition of the word). The value can be any PowerShell object: a string, a number, an array, another hash table, etc.

Think of it like a rolodex or a phone book: you look up a unique name (the key) to get their information (the value).

---

### 1. Creating Hash Tables

There are a few ways to create a hash table. The `@{}` syntax is the most common.

#### Basic Hash Table
The order of elements is not guaranteed in a standard hash table.

```powershell
# Syntax: @{ Key1 = Value1; Key2 = Value2 }
$user = @{
    Name      = "John Doe"
    UserID    = 1024
    IsAdmin   = $false
    Computers = @("PC01", "LAPTOP05") # The value can be an array
}

# Display the hash table
$user
```
**Output:**
```
Name                           Value
----                           -----
UserID                         1024
IsAdmin                        False
Computers                      {PC01, LAPTOP05}
Name                           John Doe
```
*(Notice the order might not be what you typed)*

#### Ordered Hash Table
If you need to preserve the insertion order, use the `[ordered]` type accelerator. This is extremely useful for generating structured output like JSON or CSV.

```powershell
$orderedUser = [ordered]@{
    Name      = "Jane Doe"
    UserID    = 2048
    IsAdmin   = $true
    Computers = @("PC02", "SERVER01")
}

# Display the ordered hash table
$orderedUser
```
**Output (preserves order):**
```
Name                           Value
----                           -----
Name                           Jane Doe
UserID                         2048
IsAdmin                        True
Computers                      {PC02, SERVER01}
```

---

### 2. Accessing and Modifying Data

#### Accessing Values
You can access the value associated with a key using either dot notation or square bracket notation.

```powershell
# Using our $user hash table from before
$user = @{ Name = "John Doe"; UserID = 1024 }

# Dot notation (easiest, most common)
$user.Name

# Square bracket notation (required if the key has spaces or special characters)
$user['UserID']

# Example with a space in the key
$fileInfo = @{ "File Name" = "report.docx"; "File Size" = 4096 }
$fileInfo."File Name" # This works
$fileInfo['File Name'] # This is often considered more readable/robust
```

#### Adding or Updating Key-Value Pairs
You can add a new pair or update an existing one using simple assignment.

```powershell
$user = @{ Name = "John Doe"; UserID = 1024 }

# Add a new key-value pair
$user.Department = "IT"

# Update an existing value
$user.Name = "John A. Doe"

# You can also use the .Add() method
# Note: .Add() will throw an error if the key already exists.
$user.Add("Location", "New York")

# Display the result
$user
```

#### Checking for Keys or Values
Sometimes you need to know if a key exists before you try to use it.

```powershell
$user = @{ Name = "John Doe"; UserID = 1024 }

# Check if a key exists
$user.ContainsKey("Name")       # Returns: True
$user.ContainsKey("Department") # Returns: False

# Check if a value exists
$user.ContainsValue(1024)       # Returns: True
```

#### Removing Key-Value Pairs
Use the `.Remove()` method to delete a pair.

```powershell
$user = @{ Name = "John Doe"; UserID = 1024; Department = "IT" }
$user.Remove("Department")

# Display the result
$user
```

---

### 3. Iterating Over a Hash Table

You often need to loop through all the items in a hash table.

#### Method 1: Using `.GetEnumerator()` (Recommended)
This method gives you direct access to both the key and value in each iteration.

```powershell
$config = @{
    Server   = "SRV-DB01"
    Database = "Production"
    Port     = 1433
}

foreach ($item in $config.GetEnumerator()) {
    Write-Host "Key: $($item.Key), Value: $($item.Value)"
}
```

#### Method 2: Using the `.Keys` Property
You can loop through the keys and then use each key to look up its value.

```powershell
$config = @{
    Server   = "SRV-DB01"
    Database = "Production"
    Port     = 1433
}

foreach ($key in $config.Keys) {
    $value = $config[$key]
    Write-Host "Key: $key, Value: $value"
}
```

---

### 4. Practical Use Cases

#### Use Case 1: Splatting
Splatting is a killer feature of PowerShell. It allows you to pass a collection of parameter values to a command as a single unit. This makes your code much cleaner.

```powershell
# Instead of this long, hard-to-read command:
# Get-ADUser -Filter 'Name -like "S*"' -Properties DisplayName, EmailAddress -Server "dc01.domain.local"

# You can do this:
$splatParams = @{
    Filter     = 'Name -like "S*"'
    Properties = "DisplayName", "EmailAddress"
    Server     = "dc01.domain.local"
}

# Then "splat" the hash table to the command using '@' instead of '$'
Get-ADUser @splatParams
```

#### Use Case 2: Creating Custom Objects
Hash tables are the easiest way to create a `[PSCustomObject]`.

```powershell
$obj = [PSCustomObject]@{
    ComputerName = "WEB01"
    Status       = "Online"
    IPAddress    = "192.168.1.10"
}

# Now you have a real object you can pipe to other cmdlets
$obj | Format-Table
$obj | Export-Csv -Path "./status.csv" -NoTypeInformation
```

#### Use Case 3: Working with JSON
Hash tables convert seamlessly to and from JSON, making them perfect for working with APIs and configuration files.

```powershell
# Create an ordered hash table for clean JSON output
$config = [ordered]@{
    APIVersion = "v2"
    Settings = @{
        Timeout  = 30
        Retries  = 3
        Endpoint = "https://api.example.com/data"
    }
}

# Convert the hash table to a JSON string
$json = $config | ConvertTo-Json

# Write it to a file
$json | Out-File -FilePath "./config.json"

# Read it back in and convert it to a PowerShell object (which will be a PSCustomObject)
$newConfig = Get-Content -Path "./config.json" | ConvertFrom-Json
$newConfig.Settings.Endpoint # Access nested properties
```

### Hash Table Cheatsheet

| Action | Syntax | Example |
| :--- | :--- | :--- |
| **Create** | `@ { Key = Value }` | `$ht = @{ Name = "File" }` |
| **Create Ordered** | `[ordered]@{}` | `$ht = [ordered]@{ A=1; B=2 }` |
| **Access Value** | `$ht.Key` or `$ht['Key']` | `$ht.Name` or `$ht['Name']` |
| **Add/Update** | `$ht.Key = NewValue` | `$ht.Name = "Report"` |
| **Add (Strict)** | `$ht.Add("Key", "Value")` | `$ht.Add("Size", 1024)` |
| **Remove** | `$ht.Remove("Key")` | `$ht.Remove("Size")` |
| **Check for Key** | `$ht.ContainsKey("Key")` | `$ht.ContainsKey("Name")` |
| **Iterate** | `foreach($i in $ht.GetEnumerator())`| `foreach($i in $ht.GetEnumerator()){...}`|
| **Get All Keys** | `$ht.Keys` | `$ht.Keys` |
| **Get All Values** | `$ht.Values` | `$ht.Values` |
***
ways to do input in powershell
***
Of course! Getting input from a user is a fundamental part of scripting. PowerShell provides several powerful and flexible ways to do this, each suited for different scenarios.

Here's a breakdown of the primary methods, from the simplest to the most advanced.

### Cheatsheet: Ways to Get Input

| Method | Best Use Case | Example |
| :--- | :--- | :--- |
| **`Read-Host`** | Quick, simple interactive prompt for a single piece of text. | `$name = Read-Host -Prompt "Enter your name"` |
| **Parameters (`param`)** | **Best Practice.** For creating reusable, automatable scripts and functions. | `param([string]$ComputerName)` |
| **`Out-GridView`** | A graphical menu for letting a user select one or more items from a list. | `$services \| Out-GridView -PassThru` |
| **`PromptForChoice`** | A standardized, text-based menu for simple choices (e.g., Yes/No/Cancel). | `$host.UI.PromptForChoice(...)` |
| **Input from Files** | For non-interactive, automated scripts that process bulk data. | `Get-Content servers.txt` or `Import-Csv users.csv`|

---

### 1. Read-Host: Simple Text Input

This is the most straightforward way to pause a script and ask the user to type something.

#### Basic Usage
```powershell
# Prompt the user for their name and store it in a variable
$userName = Read-Host -Prompt "Please enter the username"

# Prompt for a computer name
$computerName = Read-Host -Prompt "Enter the computer name to ping"

# Use the input
Write-Host "Pinging $computerName..."
Test-Connection -ComputerName $computerName -Count 1
```

#### Secure Input (for Passwords)
For sensitive information, `Read-Host` can mask the input and store it as a `SecureString` object.

```powershell
$password = Read-Host -Prompt "Enter your password" -AsSecureString

# The $password variable now holds a SecureString, not plain text.
# Many cmdlets, like Get-Credential, accept SecureStrings directly.
$credential = New-Object System.Management.Automation.PSCredential("username", $password)
```

**Pros:**
*   Extremely simple to use.
*   Great for quick, informal scripts.

**Cons:**
*   Halts script execution completely until the user responds.
*   Not suitable for automated scripts (as there's no user to provide input).
*   Input is just a string; you have to validate it yourself.

---

### 2. Script Parameters (`param` block): The Professional Method

This is the **recommended best practice** for any script or function you plan to reuse. It makes your scripts more robust, self-documenting, and automatable.

Parameters are defined at the very top of your script in a `param()` block.

#### Basic Example
```powershell
# Save this as MyScript.ps1
param (
    $ServiceName
)

Write-Host "The status of the '$ServiceName' service is:"
Get-Service -Name $ServiceName
```
**How to run it:**
```powershell
.\MyScript.ps1 -ServiceName "Spooler"
```

#### Advanced Example with Validation
This is where parameters really shine. You can make them mandatory, validate the input, and provide help messages.

```powershell
# Save this as Control-Service.ps1
param (
    [Parameter(Mandatory = $true, HelpMessage = "Enter the name of the service.")]
    [string]$ServiceName,

    [Parameter(Mandatory = $true, HelpMessage = "Choose an action.")]
    [ValidateSet("Start", "Stop", "Restart")]
    [string]$Action
)

# The script logic
switch ($Action) {
    "Start"   { Start-Service -Name $ServiceName }
    "Stop"    { Stop-Service -Name $ServiceName }
    "Restart" { Restart-Service -Name $ServiceName }
}

Write-Host "Action '$Action' performed on service '$ServiceName'."
```
**How it works:**
*   If you run `.\Control-Service.ps1` without parameters, PowerShell will **automatically prompt you** for them because they are `Mandatory`.
*   If you try `.\Control-Service.ps1 -Action "Delete"`, PowerShell will throw an error because "Delete" is not in the `ValidateSet`.

**Pros:**
*   **Enables automation.** Scripts can be called by other scripts or scheduled tasks.
*   **Robust.** Built-in validation prevents bad user input.
*   **Self-documenting.** `Get-Help .\Control-Service.ps1` will show the parameters.
*   The PowerShell standard and best practice.

**Cons:**
*   Slightly more code to write initially.

---

### 3. Out-GridView: A User-Friendly Graphical Menu

This is a fantastic way to present a list of choices to a user in a sortable, filterable grid.

The key is to pipe a collection of objects to `Out-GridView` and use the `-PassThru` switch to return the item(s) the user selects.

```powershell
# 1. Get a list of all running services
$runningServices = Get-Service | Where-Object { $_.Status -eq 'Running' }

# 2. Display them in a grid and let the user pick one.
#    -Title gives the window a custom title.
#    -PassThru sends the selected object back to the pipeline.
#    -OutputMode Single ensures only one item can be selected.
$selectedService = $runningServices | Out-GridView -Title "Please select a service to restart" -PassThru -OutputMode Single

# 3. Check if the user selected something (didn't just close the window)
if ($selectedService) {
    Write-Host "You chose to restart $($selectedService.Name)"
    # Uncomment the line below to actually perform the action
    # Restart-Service -Name $selectedService.Name -WhatIf
} else {
    Write-Host "No service was selected."
}
```

**Pros:**
*   Extremely user-friendly.
*   Allows the user to sort and filter the list before choosing.
*   Can allow for single or multiple selections (`-OutputMode Multiple`).

**Cons:**
*   Requires a graphical environment (won't work over a basic SSH session or in some CI/CD pipelines).
*   Cannot be automated.

---

### 4. $host.UI.PromptForChoice: A Standardized Menu

This provides a simple, text-based menu of choices. It's more structured than `Read-Host` for a set of specific options like "Yes/No/Cancel".

```powershell
$title = "Confirm Deletion"
$message = "Are you sure you want to delete the temporary files?"

# Define the choices
$choiceYes = [System.Management.Automation.Host.ChoiceDescription]::new("&Yes", "Deletes all temporary files.")
$choiceNo = [System.Management.Automation.Host.ChoiceDescription]::new("&No", "Cancels the operation.")
$choices = [$choiceYes, $choiceNo]

# Prompt the user. The 0 indicates the default choice is the first one ("Yes").
$decision = $host.UI.PromptForChoice($title, $message, $choices, 0)

# The result is the *index* of the choice (0 for Yes, 1 for No)
switch ($decision) {
    0 { Write-Host "Deleting files..." }
    1 { Write-Host "Operation cancelled." }
}
```
**When you run this, you see:**
```
Confirm Deletion
Are you sure you want to delete the temporary files?
[Y] Yes  [N] No  [?] Help (default is "Y"):
```

**Pros:**
*   Provides a standard, recognizable prompt.
*   Handles keyboard shortcuts (Y, N) automatically.
*   More robust than parsing a `Read-Host` string for "yes" or "no".

**Cons:**
*   Verbose to set up.

---

### 5. Input from Files (for Automation)

For automation, you don't want interactive prompts. The "input" comes from a file.

#### Simple List with `Get-Content`
If you have a file `servers.txt` with one server name per line:
```
Server01
Server02
Database01
```

```powershell
$servers = Get-Content -Path C:\temp\servers.txt
foreach ($server in $servers) {
    Write-Host "Checking status of $server"
    Test-Connection -ComputerName $server -Count 1 -Quiet
}
```

#### Structured Data with `Import-Csv`
This is much more powerful. If you have a file `users.csv`:
```csv
UserName,Department,Manager
jdoe,IT,bsmith
asmith,Sales,jchan
```

```powershell
$users = Import-Csv -Path C:\data\users.csv
foreach ($user in $users) {
    # Import-Csv creates objects with properties matching the headers
    Write-Host "Processing user $($user.UserName) in department $($user.Department)..."
    # Set-ADUser -Identity $user.UserName -Department $user.Department -Manager $user.Manager
}
```

### Which Method Should I Choose?

*   **Is this a reusable script for you or others?** -> Use **Parameters (`param`)**.
*   **Do you just need a quick value inside a simple script?** -> Use **`Read-Host`**.
*   **Do you want the user to pick an item from a generated list?** -> Use **`Out-GridView`**.
*   **Do you need a simple "Yes/No" confirmation?** -> Use **`$host.UI.PromptForChoice`**.
*   **Is this a script for bulk processing or automation?** -> Get input from a **File** (`Import-Csv`).
***
how to access sharepoint with powershell
***
Of course. Accessing SharePoint with PowerShell is a very common and powerful way for administrators and developers to automate tasks, manage sites, and manipulate data.

The most important first question is: **Are you using SharePoint Online (part of Microsoft 365) or SharePoint On-Premises?**

The tools and methods are different for each. The modern, community-driven **PnP.PowerShell** module is the recommended way for both, but the traditional methods are still relevant.

---

### Method 1: SharePoint Online (Microsoft 365) - The Modern Way

For SharePoint Online, the **PnP.PowerShell** module is the de facto standard. It's more powerful, intuitive, and receives more frequent updates than the older official Microsoft module.

#### Step 1: Install the PnP.PowerShell Module
If you've never used it, you need to install it first. Open a PowerShell 7 (recommended) or Windows PowerShell 5.1 terminal **as an administrator** and run:

```powershell
Install-Module -Name PnP.PowerShell
```
If you get prompted about an untrusted repository (PSGallery), type `Y` and press Enter.

#### Step 2: Connect to Your SharePoint Site
This is the most critical step. There are a few ways to authenticate.

**A) Interactive Login (Easiest, for manual tasks)**
This will open a browser window for you to log in with your M365 credentials. It works perfectly with Multi-Factor Authentication (MFA).

```powershell
# Replace with the URL of your SharePoint site
$siteUrl = "https://yourtenant.sharepoint.com/sites/YourSite"

# The -Interactive switch will trigger the browser login
Connect-PnPOnline -Url $siteUrl -Interactive
```

**B) App-Only Authentication (Best Practice for Scripts & Automation)**
For unattended scripts, you cannot use an interactive login. You should register an "App" in Azure AD and grant it permissions to SharePoint. This is the most secure and reliable method for automation.

You would first create an App Registration in Azure AD and get its:
*   Tenant ID
*   Client ID (App ID)
*   Client Secret or Certificate Thumbprint

```powershell
# --- Using a Client Secret (simpler to set up) ---
$siteUrl = "https://yourtenant.sharepoint.com/sites/YourSite"
$clientId = "your-app-id-guid"
$clientSecret = "your-app-secret-here" # Or get from Azure Key Vault

Connect-PnPOnline -Url $siteUrl -ClientId $clientId -ClientSecret $clientSecret


# --- Using a Certificate (more secure) ---
$siteUrl = "https://yourtenant.sharepoint.com/sites/YourSite"
$clientId = "your-app-id-guid"
$tenantId = "your-tenant-id-guid"
$certThumbprint = "thumbprint-of-your-certificate"

Connect-PnPOnline -Url $siteUrl -ClientId $clientId -Tenant $tenantId -Thumbprint $certThumbprint
```

#### Step 3: Perform Actions (Practical Examples)

Once connected, you can perform a huge variety of tasks.

**Example 1: Get Site Information**
```powershell
# Get information about the site you are connected to
$web = Get-PnPWeb
Write-Host "Site Title: $($web.Title)"
Write-Host "Site URL: $($web.Url)"
```

**Example 2: Read Items from a List**
Let's say you have a list named "Project Tasks".

```powershell
# Get all items from the "Project Tasks" list
$items = Get-PnPListItem -List "Project Tasks"

# Loop through each item and display its properties
foreach ($item in $items) {
    # Use ['FieldName'] to access column values
    Write-Host "Task: $($item['Title']), Status: $($item['Status'])"
}
```

**Example 3: Add an Item to a List**
```powershell
# Add a new item to the "Project Tasks" list
# The -Values parameter takes a hash table of Field=Value pairs
Add-PnPListItem -List "Project Tasks" -Values @{
    "Title"  = "Automate report generation";
    "Status" = "Not Started";
    "DueDate" = (Get-Date).AddDays(7)
}
```

**Example 4: Upload a File to a Document Library**
Let's say you have a library named "Shared Documents".

```powershell
$filePath = "C:\Reports\MonthlyReport.docx"
$libraryName = "Shared Documents"

# Check if file exists before uploading
if (Test-Path $filePath) {
    Add-PnPFile -Path $filePath -Folder $libraryName
    Write-Host "Successfully uploaded $filePath to $libraryName"
} else {
    Write-Host "Error: File not found at $filePath" -ForegroundColor Red
}
```

**Example 5: Add a User to a SharePoint Group**
```powershell
$userEmail = "adele.vance@yourtenant.onmicrosoft.com"
$groupName = "Project Team Members"

# Adds the user to the "Project Team Members" group for the current site
Add-PnPGroupMember -LoginName $userEmail -Group $groupName
```

---

### Method 2: SharePoint On-Premises

You have two main options for On-Premises.

#### Option A: SharePoint Management Shell (The "Old" Way)
This is a special PowerShell console that is installed with SharePoint on the server itself.

*   **Requirement:** You must be logged into one of the SharePoint servers in the farm. You cannot run these commands from your local machine.
*   **How to launch:** On the SharePoint server, search for "SharePoint [YourVersion] Management Shell" and run it as administrator.

**Examples:**

```powershell
# No connection command is needed; you are already "in" the farm

# Get a reference to a site collection
$site = Get-SPSite "http://yourserver/sites/YourSite"

# Get the root web of that site collection
$web = $site.RootWeb

Write-Host "Site Title: $($web.Title)"

# Get all lists in the web
$web.Lists | Select-Object Title, ItemCount

# Remember to dispose of objects to prevent memory leaks!
$web.Dispose()
$site.Dispose()
```
**This method is less common now unless you are doing deep farm-level configuration.**

#### Option B: PnP.PowerShell (The "Modern" Way for On-Prem)
Yes, you can use the **same PnP.PowerShell module** to connect to SharePoint On-Premises! This provides a consistent experience if you work in a hybrid environment.

**Step 1: Install PnP.PowerShell** (same as for Online)
```powershell
Install-Module -Name PnP.PowerShell
```

**Step 2: Connect to your On-Premises Site**
The connection command is slightly different. You will typically use Windows credentials.

```powershell
# URL of your On-Premises site
$siteUrl = "http://your-sp-server/sites/YourSite"

# Get credentials for the current user or specify a different user
$credentials = Get-Credential

Connect-PnPOnline -Url $siteUrl -Credentials $credentials
```

**Step 3: Perform Actions (Examples)**
The great news is that **the commands are almost identical to the SharePoint Online versions!**

```powershell
# Get all items from the "Project Tasks" list
$items = Get-PnPListItem -List "Project Tasks"

# Add a new item
Add-PnPListItem -List "Project Tasks" -Values @{ "Title" = "On-Prem task" }

# Upload a file
Add-PnPFile -Path "C:\Data\file.pdf" -Folder "Shared Documents"
```

### Summary and Recommendation

| Scenario | Recommended Module | Why? |
| :--- | :--- | :--- |
| **SharePoint Online** | **PnP.PowerShell** | Modern, full-featured, supports MFA, supports App-Only auth for automation. It is the community standard. |
| **SharePoint On-Premises** | **PnP.PowerShell** | Provides a modern, consistent command set that works for both On-Prem and Online. Allows you to run scripts from your own machine, not just the server. |
| **Deep Farm Configuration (On-Prem only)** | **SharePoint Management Shell** | Required for certain farm-level cmdlets (`Get-SPFarm`, `Get-SPServiceInstance`, etc.) that PnP does not cover. |

**Final Tip:** For any script, always start by storing your URLs and list names in variables at the top. This makes them much easier to read and maintain.
***
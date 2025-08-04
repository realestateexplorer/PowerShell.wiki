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

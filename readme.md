# CVE-2026-142748 Patch Checker

According to the [Microsoft Security Response Center](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748), this PowerShell script automatically checks which patch should be downloaded and installed.

## Usage

1. Run PowerShell as Administrator.
2. Set the execution policy for the current process:

   ```powershell
   Set-ExecutionPolicy -Scope Process Bypass
   ```

3. Run the script:

   ```powershell
   .\Check-CVE-2026-142748_v02.ps1
   ```

4. The script prints a link to the required patch, for example:

   ```text
   LINKS TO PATCHES (download and install these)

   KB5137289 - .NET Framework 3.5 and 4.8 (Windows Server 2019)
     Needed on : COM-DEV06
     Article   : https://support.microsoft.com/help/5137289
     Download  : https://www.catalog.update.microsoft.com/Search.aspx?q=KB5137289
   ```

5. Open the download link and select **Download**.
6. Download the `.msu` file from the pop-up window, then run it.
7. Restart the computer.

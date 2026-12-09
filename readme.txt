According to security vulanerability 
https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748

I wrote a PS Script that automatically check what patch should be downloaded and installed.



1. Run elevated PowerShell (run as Administrator)

2. Run the command

Set-ExecutionPolicy -Scope Process Bypass

3. Run the script

.\Check-CVE-2026-142748_v02.ps1

4. You will get a download link 
   Like this:

==============================================================================
  LINKS TO PATCHES  (download and install these)
==============================================================================
  KB5137289 - .NET Framework 3.5 and 4.8 (Windows Server 2019)
    Needed on : COM-DEV06
    Article   : https://support.microsoft.com/help/5137289
    Download  : https://www.catalog.update.microsoft.com/Search.aspx?q=KB5137289

5. Go to that link
6. Press download
7. Download in popup window msu file
8. Run it
9. Reset a computer.

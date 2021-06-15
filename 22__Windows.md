# Windows CLI clients

This chapter documents CLI client configurations of built-in Windows OS system tools, which can be used to upload files, using HTTP.
This list is by no means comprehensive. Many alternatives exist, on top of the most commonly encountered options, listed here. The same applies to the methods documented here (i.e. the clients, documented here, may be used in different/additional ways, to achieve the same goal).
This list may be updated/expanded.

Tested environments:
  * Windows 10 Pro x64 build 19042 + PowerShell 5.1.19041.906

NOTES:
* all commands require modifying variable values, marked with angle brackets (e.g. ```$TARGET_FILE="<LOCAL_FILE_NAME>"``` ➔ ```$TARGET_FILE="data.csv"```)
  * user-specified variables are defined at the start of each one-line command (up until ```echo '[*] STARTING FILE UPLOAD'```; modify these)
* in order to transfer more than one file at once, copy all target files into a writable directory and compress it (e.g. using built-in ZIP/PowerShell ZIP or [7z](https://7-zip.org)), into one file and upload that file
  * alternatively, modify the respective client command, as required
* all client configurations follow the same process
  * HTTP: (if applicable,) create Authentication header, manually ➔ (if applicable,) generate data boundary marker ➔ compress target file using PowerShell ZIP ➔ split ZIP file in chunks ➔ (if applicable,) construct POST body for each ZIP file chunk ➔ upload each ZIP file chunk, using specified client; display server response ➔ calculate MD5 checksum of each ZIP file chunk; delete all temporary files ➔ delete ZIP file; calculate MD5 checksum of target file
  * HTTPS: (if applicable,) create Authentication header, manually ➔ (if applicable,) obtain and process X.509 certificate ➔ (if applicable,) save X.509 certificate, locally; display relevant details ➔ (if applicable,) store certificate on local machine certificate store ➔ (if applicable,) modify ```hosts``` file ➔ (if applicable,) generate data boundary marker ➔ compress target file using PowerShell ZIP ➔ split ZIP file in chunks ➔ (if applicable,) construct POST body for each ZIP file chunk ➔ upload each ZIP file chunk, using specified client; display server response ➔ calculate MD5 checksum of each ZIP file chunk; delete all temporary files ➔ (if applicable,) restore ```hosts``` file ➔ (if applicable,) delete locally saved X.509 certificate ➔ delete ZIP file; calculate MD5 checksum of target file
* all commands, listed here, have been tested and should cover most commonly encountered environments/scenarios
  * additionally adapt (i.e. modify/fine tune), if/where required
    * if (for any reason) it is not possible to use PowerShell ZIP, use another available file archiving tool or upload uncompressed (change value of ```Content-Type```, accordingly)
    * to make compatible with older PowerShell builds, within supported PowerShell versions, some PowerShell cmdlets may require further tuning (not tested)
    * to make compatible with older PowerShell versions/Windows OS-es, if not supported, completely avoid using PowerShell ZIP (not tested)
    * if required, change chunk size
* server may get stuck (i.e. become unresponsive/disfunctional), during consecutive uploads of large files
  * during testing, all such encountered issues were successfully solved, via server and PowerShell session restart
* for the sake of providing a better overview on this page, (only) two sets of screenshots are provided, per client (instead of providing them for each available command; with the exception of CLM versions)
  * one for the most secure client configuration, for scenarios with local administrative privileges available
  * one for the most secure client configuration, for scenarios with no local administrative privileges available
  * since less secure configurations are derived from more secure configurations, those screenshots should suffice (i.e. provide a picture)
* confirmed to be working with the following tools:
  * [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
  * [netcat](https://eternallybored.org/misc/netcat/)

Further details are documented separately, for each client:
* [```Invoke-RestMethod```](https://github.com/lighthouseitsecurity/barabbas/wiki/2_2_1___Invoke_RestMethod)
* [```Invoke-WebRequest```](https://github.com/lighthouseitsecurity/barabbas/wiki/2_2_2___Invoke_WebRequest)
* [```System.Net.WebClient```](https://github.com/lighthouseitsecurity/barabbas/wiki/2_2_3___System.Net.WebClient)
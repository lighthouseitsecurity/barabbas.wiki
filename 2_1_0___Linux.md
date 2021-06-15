# Linux CLI clients

This chapter documents CLI client configurations of Linux-based OS system tools, pre-installed on (most) major distributions, which can be used to upload files, using HTTP.
This list is by no means comprehensive. Many alternatives exist, on top of the most commonly encountered options, listed here. The same applies to the methods documented here (i.e. the clients, documented here, may be used in different/additional ways, to achieve the same goal).
This list may be updated/expanded.

Tested environments:
  * Debian 10 + Python 3.7.3
  * Ubuntu 20.04 LTS + Python 3.8.5

NOTES:
* all commands require modifying variable values, marked with angle brackets (e.g. ```TARGET_FILE="<LOCAL_FILE_NAME>"``` ➔ ```TARGET_FILE="data.csv"```)
  * user-specified variables are defined at the start of each one-line command (up until ```echo '[*] STARTING FILE UPLOAD'```; modify these)
* in order to transfer more than one file at once, copy all target files into a writable directory and compress it (e.g. using ```tar```, ```zip```, ```gzip``` or any other available file archiving tool), into one file and upload that file
  * alternatively, modify the respective client command, as required
* all client configurations follow the same process
  * HTTP: (if applicable,) generate data boundary marker ➔ compress target file using ```tar``` ➔ split TAR.GZ file in chunks ➔ (if applicable,) construct POST body for each TAR.GZ file chunk ➔ upload each TAR.GZ file chunk, using specified client; display server response ➔ calculate MD5 checksum of each TAR.GZ file chunk; delete all temporary files ➔ delete TAR.GZ file; calculate MD5 checksum of target file
  * HTTPS: (if applicable,) obtain and process X.509 certificate ➔ (if applicable,) save X.509 certificate, locally; display relevant details ➔ (if applicable,) modify ```hosts``` file ➔ (if applicable,) generate data boundary marker ➔ compress target file using ```tar``` ➔ split TAR.GZ file in chunks ➔ (if applicable,) construct POST body for each TAR.GZ file chunk ➔ upload each TAR.GZ file chunk, using specified client; display server response ➔ calculate MD5 checksum of each TAR.GZ file chunk; delete all temporary files ➔ (if applicable,) restore ```hosts``` file ➔ (if applicable,) delete locally saved X.509 certificate ➔ delete TAR.GZ file; calculate MD5 checksum of target file
* all commands, listed here, have been tested and should cover most commonly encountered environments/scenarios
  * additionally adapt (i.e. modify/fine tune), if/where required
    * if ```head``` and/or ```tr``` command(s) are not available, use a static marker
    * if the ```tar``` command is not available, use another available file archiving tool
    * if required, change chunk size
* server may get stuck (i.e. become unresponsive/disfunctional), during consecutive uploads of large files
  * during testing, all such encountered issues were successfully solved, via server restart
* for the sake of providing a better overview on this page, (only) two sets of screenshots are provided, per client (instead of providing them for each available command)
  * one for the most secure client configuration, for scenarios with local administrative privileges available
  * one for the most secure client configuration, for scenarios with no local administrative privileges available
  * since less secure configurations are derived from more secure configurations, those screenshots should suffice (i.e. provide a picture)

Further details are documented separately, for each client:
* [```wget```](https://github.com/lighthouseitsecurity/barabbas/wiki/2_1_1___wget)
* [```curl```](https://github.com/lighthouseitsecurity/barabbas/wiki/2_1_2___curl)
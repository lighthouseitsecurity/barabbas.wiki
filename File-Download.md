# File Download

**OVERVIEW**:
* [Windows](https://github.com/lighthouseitsecurity/barabbas/wiki/DL_-_Windows_OS#file-download--windows)
* [Linux](https://github.com/lighthouseitsecurity/barabbas/wiki/DL_-_Linux_OS#file-download--linux)
* [OS Agnostic](https://github.com/lighthouseitsecurity/barabbas/wiki/DL_-_OS_Agnostic#file-download--os-agnostic)

<p align="justify">This chapter documents all clients, tested for file download (SERVER ➔ CLIENT) via HTTP. These fall under <i>Ingress Tool Transfer</i>, as categorized by MITRE ATT&CK [1].</p>

<p align="justify"><b>NOTE</b>: All file download test cases were conducted using test files of various sizes (10KB; 200KB; 1MB; 10MB; 200MB). In every test case, the file with the largest size, with which the download was successful, within a reasonable timeframe (up to a few minutes; local network), was documented. This can be used as a rough reference point, to compare the performance of the documented techniques.</p>

MD5 checksums of used test files:
* `76b4060a4313558ddc665a52b66d47d1  testfile_10KB`
* `c19788a91c0af6d403e04da76702d274  testfile_200KB`
* `7a2dfdb1ff3a84602c3ad3d2bc9503af  testfile_1MB`
* `97d28265d74c44079eca823879d019de  testfile_10MB`
* `d3f7cd6ccbc23d56e3b47dbf807b439b  testfile_200MB`

## References

[1] [https://attack.mitre.org/techniques/T1105/](https://attack.mitre.org/techniques/T1105/)
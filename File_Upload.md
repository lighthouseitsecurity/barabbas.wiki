# File Upload

This chapter documents all clients, tested for file upload (CLIENT ➔ SERVER) via HTTP. It contains the following subchapters:
* [Windows](https://github.com/lighthouseitsecurity/barabbas/wiki/UL_-_Windows_OS#file-upload--windows)
* [Linux](https://github.com/lighthouseitsecurity/barabbas/wiki/UL_-_Linux_OS#file-upload--linux)
* [OS Agnostic](https://github.com/lighthouseitsecurity/barabbas/wiki/UL_-_OS_Agnostic#file-upload--os-agnostic)


The covered attack techniques roughly fall under some of the subcategories of *Exfiltration*, as categorized by MITRE ATT&CK [1].

<p align="justify"><b>NOTE</b>: All file upload test cases were conducted using test files of various sizes (10KB; 200KB; 1MB; 10MB; 200MB). In every test case, the file with the largest size, with which the download was successful, within a reasonable timeframe (up to a few minutes; local network), was documented. This can be used as a rough reference point, to compare the performance of the documented techniques.</p>

<br>

[1] [https://attack.mitre.org/tactics/TA0010/](https://attack.mitre.org/tactics/TA0010/)
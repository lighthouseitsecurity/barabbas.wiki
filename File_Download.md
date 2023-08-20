# File Download

This chapter documents all clients, tested for file download (SERVER ➔ CLIENT) via HTTP. It contains the following subchapters:
* [Windows](https://github.com/lighthouseitsecurity/barabbas/wiki/DL_-_Windows_OS#file-download--windows)
* [Linux](https://github.com/lighthouseitsecurity/barabbas/wiki/DL_-_Linux_OS#file-download--linux)
* [OS Agnostic](https://github.com/lighthouseitsecurity/barabbas/wiki/DL_-_OS_Agnostic#file-download--os-agnostic)


The covered attack techniques fall under the category of *Ingress Tool Transfer*, as categorized by MITRE ATT&CK [1].

<p align="justify"><b>NOTE</b>: All file download test cases were conducted using test files of various sizes (10KB; 200KB; 1MB; 10MB; 200MB). In every test case, the file with the largest size, with which the download was successful, within a reasonable timeframe (up to a few minutes; local network), was documented. This can be used as a rough reference point, to compare the performance of the documented techniques.</p>

<br>

[1] [https://attack.mitre.org/techniques/T1105/](https://attack.mitre.org/techniques/T1105/)
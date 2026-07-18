# File Download ➔ OS Agnostic ➔ Web Browsers

**OVERVIEW**:
| Name | HTTP | HTTPS | Self-Signed X.509 | Max file size |
| :--- | :---: | :---: | :---: | :--- |
| [Mozilla Firefox](https://github.com/lighthouseitsecurity/barabbas/wiki/DL_-_OSA_-_Web_Browsers#mozilla-firefox-http-https) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | **200 MB** |
| [Google Chrome](https://github.com/lighthouseitsecurity/barabbas/wiki/DL_-_OSA_-_Web_Browsers#google-chrome-http-https) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | **200 MB** |
| [Microsoft Edge](https://github.com/lighthouseitsecurity/barabbas/wiki/DL_-_OSA_-_Web_Browsers#microsoft-edge-http-https) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | **200 MB** |

**NOTES**:
* documented this chapter for the sake of coverage and consistency
* documented only the process for HTTPS 
  * all steps related to HTTP contained within HTTPS
  * also covering authentication (optional step)
* for the sake of brevity, documenting each process for Windows OS only
  * process for Linux OS has minor (self-explanatory) differences
* using GUI clients preferred over using CLI clients for file transfer
  * faster
  * more reliable

## Mozilla Firefox (HTTP; HTTPS)

[https://www.mozilla.org/en-US/firefox/new/](https://www.mozilla.org/en-US/firefox/new/)

TESTED ON: Windows 10 (22H2)

**1. clear web browser's cache**

*(Ctrl+Shift+Del)*

*Time range to clear: ➔ (select) Everything*

*(mark all checkboxes)*

*Clear Now*

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_firefox_-_1-5.jpg">
  </kbd>
</p>

**2. navigate to attacker web server**

[https://192.168.5.11/](https://192.168.5.11/)

**3. accept self-signed X.509 certificate**

*Advanced... ➔ Accept the Risk and Continue*

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_firefox_-_2-5.jpg">
  </kbd>
</p>

**4. [optional] provide credentials**

*Username ➔ (provide username from barabbas output)*

*Password ➔ (provide password from barabbas output)*

*Sign in*

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_firefox_-_3-5.jpg">
  </kbd>
</p>

**5. download file**

*(right click target file) ➔ Save Link As...*

*(specify output directory)*

*Save*

**NOTE**: in case download fails (*Network error*), refresh web page in web browser (press *F5*) and repeat this step

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_firefox_-_4-5.jpg">
  </kbd>
</p>

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_firefox_-_5-5.jpg">
  </kbd>
</p>

## Google Chrome (HTTP; HTTPS)

[https://www.google.com/chrome/index.html](https://www.google.com/chrome/index.html)

TESTED ON: Windows 10 (22H2)

**1. clear web browser's cache**

*(Ctrl+Shift+Del)*

*[tab] Advanced*

*Time range ➔ (select) All time*

*(mark all checkboxes)*

*Clear data*

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_chrome_-_1-5.jpg">
  </kbd>
</p>

**2. navigate to attacker web server**

[https://192.168.5.11/](https://192.168.5.11/)

**3. accept self-signed X.509 certificate**

*Advanced ➔ Proceed to (target) (unsafe)*

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_chrome_-_2-5.jpg">
  </kbd>
</p>

**4. [optional] provide credentials**

*Username ➔ (provide username from barabbas output)*

*Password ➔ (provide password from barabbas output)*

*Sign in*

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_chrome_-_3-5.jpg">
  </kbd>
</p>

**5. download file**

*(right click target file) ➔ Save link as...*

*(specify output directory)*

*Save*

**NOTE**: in case download fails (*Network error*), refresh web page in web browser (press *F5*) and repeat this step

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_chrome_-_4-5.jpg">
  </kbd>
</p>

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_chrome_-_5-5.jpg">
  </kbd>
</p>

## Microsoft Edge (HTTP; HTTPS)

[https://www.microsoft.com/en-us/edge](https://www.microsoft.com/en-us/edge)

TESTED ON: Windows 10 (22H2)

**1. clear web browser's cache**

*(Ctrl+Shift+Del)*

*Time range ➔ (select) All time*

*(mark all checkboxes)*

*Clear now*

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_edge_-_1-5.jpg">
  </kbd>
</p>

**2. navigate to attacker web server**

[https://192.168.5.11/](https://192.168.5.11/)

**3. accept self-signed X.509 certificate**

*Advanced ➔ Continue to (target) (unsafe)*

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_edge_-_2-5.jpg">
  </kbd>
</p>

**4. [optional] provide credentials**

*Username ➔ (provide username from barabbas output)*

*Password ➔ (provide password from barabbas output)*

*Sign in*

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_edge_-_3-5.jpg">
  </kbd>
</p>

**5. download file**

*(right click target file) ➔ Save link as*

*(specify output directory)*

*Save*

**NOTE**: in case download fails (*Network error*), refresh web page in web browser (press *F5*) and repeat this step

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_edge_-_4-5.jpg">
  </kbd>
</p>

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/client/brows/dl/barabbas_-_client_-_brows_-_dl_-_edge_-_5-5.jpg">
  </kbd>
</p>

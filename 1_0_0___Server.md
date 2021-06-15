# Server configurations

The following configurations represent typical/commonly used server configurations.

In addition, to any of them, it is possible to further specify:
* the listening local network interface (```-i LOCAL_IFACE_IP```)
  * default: listens on all local network interfaces
* the listening TCP port (```-p PORT```)
  * default: 443
* the credentials, used for client authentication (```-up USERNAME:PASSWORD```)
  * default: randomly generated (username; password)
* the predefined X509 certificate (```-c X509_CERT_PATH```)
  * default: randomly generated
* the randomly generated X509 certificate's Common Name (```-cn TEMP_X509_CN```)
  * default: OS hostname
* the web root directory (```-c WEB_ROOT_PATH```)
  * default: current directory (from which barabbas is invoked)
* the IP address(es) of allowed clients (```-a CLIENT_IP_ADDR_1,CLIENT_IP_ADDR_2,...,CLIENT_IP_ADDR_N```)
  * default: allows connection from any IP address

All commands require modifying variable values, marked with angle brackets (e.g. ```-p <PORT>``` ➔ ```-p 80```).

## HTTPS; authentication

```
sudo su
barabbas
```

<p align="center">
  <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/barabbas_server_https_authn.jpg">
</p>

## HTTPS; no authentication

```
sudo su
barabbas -da
```

<p align="center">
  <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/barabbas_server_https_no_authn.jpg">
</p>

## HTTP; authentication

```
sudo su
barabbas -de -p <PORT>
```

<p align="center">
  <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/barabbas_server_http_authn.jpg">
</p>

## HTTP; no authentication

```
sudo su
barabbas -da -de -p <PORT>
```

<p align="center">
  <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/barabbas_server_http_no_authn.jpg">
</p>


Concrete examples of various client configurations, along with additional screenshots, can be found on the wiki:
* [Linux CLI clients](https://github.com/lighthouseitsecurity/barabbas/wiki/2_1_0___Linux)
* [Windows CLI clients](https://github.com/lighthouseitsecurity/barabbas/wiki/2_2_0___Windows)
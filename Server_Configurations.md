# Server Configurations

The following configurations represent typical/commonly used server configurations.

In addition, to any of them, it is possible to further specify:
* the listening local network interface (```-i <LOCAL_IFACE_IP>```)
  * default: listens on all local network interfaces
* the listening TCP port (```-p <PORT>```)
  * default: 443
* the credentials, used for client authentication (```-up <USERNAME>:<PASSWORD>```)
  * default: randomly generated (username; password)
* the predefined X.509 certificate (```-c <X509_CERT_PATH>```)
  * default: randomly generated, self-signed
* the randomly generated self-signed X.509 certificate's Common Name (```-cn <TEMP_X509_CN>```)
  * default: OS hostname
* the web root directory (```-w <WEB_ROOT_PATH>```)
  * default: current directory (from which barabbas is invoked)
* the IP address(es) of allowed clients (```-a <CLIENT_IP_ADDR_1>,<CLIENT_IP_ADDR_2>,...,<CLIENT_IP_ADDR_N>```)
  * default: allows connection from any IP address

All command line switches require modifying their respective values, marked with angle brackets (e.g. ```-p <PORT>``` ➔ ```-p 80```).

## HTTPS; authentication

```
sudo su
barabbas
```

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/server/configs/barabbas_-_server_-_https_authn_-_1-1.jpg">
  </kbd>
</p>

## HTTPS; no authentication

```
sudo su
barabbas -da
```

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/server/configs/barabbas_-_server_-_https_noauthn_-_1-1.jpg">
  </kbd>
</p>

## HTTP; authentication

```
sudo su
barabbas -de -p <PORT>
```

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/server/configs/barabbas_-_server_-_http_authn_-_1-1.jpg">
  </kbd>
</p>

## HTTP; no authentication

```
sudo su
barabbas -da -de -p <PORT>
```

<p align="center">
  <kbd>
    <img src="https://github.com/lighthouseitsecurity/barabbas/wiki/images/server/configs/barabbas_-_server_-_http_noauthn_-_1-1.jpg">
  </kbd>
</p>
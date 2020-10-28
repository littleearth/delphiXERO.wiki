# Quick Overview

The new library follows the PKCE flow [XERO PKCE Flow](https://developer.xero.com/documentation/oauth2/pkce-flow)

# Basic Steps

## Register your application

You need to create and App and obtain the Client ID, visit [XERO Developer](https://developer.xero.com/)

![](http://littleearthsolutions.net/wp-content/uploads/2020/10/xero-app.png)

### OAuth 2.0 redirect URIs

The 3 OAuth 2.0 redirect URIs are recommended however you can adjust to ports and endpoint but this is the default.

* http://localhost:58985/xero
* http://localhost:58986/xero
* http://localhost:58987/xero

_delphiXERO will start a webserver on 1 of 3 ports (This allows for ports in use or a multiuser environment) XERO only allows 3 redirect URI's_

## Obtain your Client ID

![](http://littleearthsolutions.net/wp-content/uploads/2020/10/xero-client-id.png)

## Build and launch the Xero Demo application and enter your Client ID.

![](http://littleearthsolutions.net/wp-content/uploads/2020/10/xero-demo.png)

* Click Authenticate and a browser login will appear, login and accept
* The Tenant list will now populate and you can select a tenant
* Test the application
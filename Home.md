Welcome to the shared-science wiki!


This wiki will contains mostly informations about technologies we use inside Shared Science namely Oauth2, Reverse Proxies, GCloud, Docker

**What we think will be the architecture**

Shared-Science will be a server living inside a subnet where we can spawn jobs. The SSServer will be the only external access point to it. All requests must be proxied through this.

![image](https://github.com/Dref360/shared-science/assets/8976546/b63e46aa-0665-4cdc-a3b4-d9567059fc06)

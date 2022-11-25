for WINDOWS
 
To run this app localy on HTTPS protocol, perform the following instructions:
1. install `https://chocolatey.org/`
2. install `https://community.chocolatey.org/packages/mkcert`
3. generate self signed cert and pkey executing the following command from the root of repo:
> `mkcert -key-file ./.cert/key.pem -cert-file ./.cert/cert.pem "localhost"`
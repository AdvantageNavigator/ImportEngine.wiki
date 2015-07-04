Within the `ImportEngine` library, Apache HTTP Components is used for data transfer to the Advantage Navigator import engine (see [https://hc.apache.org/](https://hc.apache.org/) for details). This wiki page shows how to handle the certificates for a secure data transmission.

## Create a keystore and import certificate
To create an empty Java keystore, execute the following lines in a command windows:

```
keytool -genkey -alias foo -keystore keystore.jks  
keytool -delete -alias foo -keystore keystore.jks
```

The first line creates a new keystore including a certificate with the alias `foo`. The second line deletes the certificate from the keystore. The result is an empty keystore file. To show all certificates in the keystore, use the following command:

```
keytool -list -v -keystore keystore.jks
```

To import a trusted CA root certificate to the keystore, use the following command:

```
keytool -import -trustcacerts -alias root -file certificate.crt -keystore keystore.jks
```
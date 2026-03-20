## Step 1: Enable TLS on the server
This procedure takes you through the process of setting up TLS on your Amazon Linux 2 server by using a self-signed digital certificate.

**Note**
A self-signed certificate is acceptable for testing but not production. If you expose your self-signed certificate to the internet, visitors to your site are greeted by security warnings.

**To enable TLS on a server**

1. Use the AWS Educate Learner Lab - and launch a free-tier **AMAZON LINUX 2023**
2. [Connect to your instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html#ec2-connect-to-instance-linux) and confirm that Apache is running. (If not installed, install httpd through yum)

> [ec2-user ~]$ sudo systemctl is-enabled httpd

If the returned value is not "enabled," start Apache and set it to start each time the system boots.

> [ec2-user ~]$ sudo systemctl start httpd && sudo systemctl enable httpd

3. To ensure that all of your software packages are up to date, perform a quick software update on your instance. This process may take a few minutes, but it is important to make sure that you have the latest security updates and bug fixes.

**Note:** The -y option installs the updates without asking for confirmation. If you would like to examine the updates before installing, you can omit this option.

> [ec2-user ~]$ sudo yum update -y

3. Now that your instance is current, add TLS support by installing the Apache module mod_ssl.

> [ec2-user ~]$ sudo yum install -y mod_ssl

Your instance now has the following files that you use to configure your secure server and create a certificate for testing:

* /etc/httpd/conf.d/ssl.conf

The configuration file for mod_ssl. It contains directives telling Apache where to find encryption keys and certificates, the TLS protocol versions to allow, and the encryption ciphers to accept.

5. Run the following command to generate a self-signed dummy certificate and key for testing.

> [ec2-user ~]$ sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/pki/tls/private/localhost.key -out /etc/pki/tls/certs/localhost.crt

Go through the choices of the certificate. I have used the following options:
* US
* VT
* Burlington
* Champlain
* ITS
* Furkan
* fpaligu@champlain.edu

This generates a new file localhost.crt in the /etc/pki/tls/certs/ directory. The specified file name matches the default that is assigned in the **SSLCertificateFile** directive in /etc/httpd/conf.d/ssl.conf.

This file contains both a self-signed certificate and the certificate's private key. Apache requires the certificate and key to be in PEM format, which consists of Base64-encoded ASCII characters framed by "BEGIN" and "END" lines, as in the following abbreviated example.
```
-----BEGIN PRIVATE KEY-----
MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQD2KKx/8Zk94m1q
3gQMZF9ZN66Ls19+3tHAgQ5Fpo9KJDhzLjOOCI8u1PTcGmAah5kEitCEc0wzmNeo
BCl0wYR6G0rGaKtK9Dn7CuIjvubtUysVyQoMVPQ97ldeakHWeRMiEJFXg6kZZ0vr
GvwnKoMh3DlK44D9dX7IDua2PlYx5+eroA+1Lqf32ZSaAO0bBIMIYTHigwbHMZoT
...
56tE7THvH7vOEf4/iUOsIrEzaMaJ0mqkmY1A70qQGQKBgBF3H1qNRNHuyMcPODFs
27hDzPDinrquSEvoZIggkDMlh2irTiipJ/GhkvTpoQlv0fK/VXw8vSgeaBuhwJvS
LXU9HvYq0U6O4FgD3nAyB9hI0BE13r1HjUvbjT7moH+RhnNz6eqqdscCS09VtRAo
4QQvAqOa8UheYeoXLdWcHaLP
-----END PRIVATE KEY-----                    

-----BEGIN CERTIFICATE-----
MIIEazCCA1OgAwIBAgICWxQwDQYJKoZIhvcNAQELBQAwgbExCzAJBgNVBAYTAi0t
MRIwEAYDVQQIDAlTb21lU3RhdGUxETAPBgNVBAcMCFNvbWVDaXR5MRkwFwYDVQQK
DBBTb21lT3JnYW5pemF0aW9uMR8wHQYDVQQLDBZTb21lT3JnYW5pemF0aW9uYWxV
bml0MRkwFwYDVQQDDBBpcC0xNzItMzEtMjAtMjM2MSQwIgYJKoZIhvcNAQkBFhVy
...
z5rRUE/XzxRLBZOoWZpNWTXJkQ3uFYH6s/sBwtHpKKZMzOvDedREjNKAvk4ws6F0
CuIjvubtUysVyQoMVPQ97ldeakHWeRMiEJFXg6kZZ0vrGvwnKoMh3DlK44D9dlU3
WanXWehT6FiSZvB4sTEXXJN2jdw8g+sHGnZ8zCOsclknYhHrCVD2vnBlZJKSZvak
3ZazhBxtQSukFMOnWPP2a0DMMFGYUHOd0BQE8sBJxg==
-----END CERTIFICATE-----
```

The file names and extensions are a convenience and have no effect on function. For example, you can call a certificate cert.crt, cert.pem, or any other file name, so long as the related directive in the ssl.conf file uses the same name.

6. Restart Apache.

> [ec2-user ~]$ sudo systemctl restart httpd

Note
Make sure that TCP port 443 is accessible on your EC2 instance via your Inbound Security Group

7. Your Apache web server should now support HTTPS (secure HTTP) over port 443. Test it by entering the IP address or fully qualified domain name of your EC2 instance into a browser URL bar with the prefix https://.

Because you are connecting to a site with a self-signed, untrusted host certificate, your browser may display a series of security warnings. Override the warnings and proceed to the site.

If a page loads, it means that you have successfully configured TLS on your server. All data passing between the browser and server is now encrypted.

8. **SUBMIT: Screenshot of your site loaded in a browser - with the HTTPS and address of your server visible**

<img width="927" height="148" alt="image" src="https://github.com/user-attachments/assets/40625a8a-fb4f-4b13-8959-abb6f018bc5a" />

<img width="454" height="170" alt="image" src="https://github.com/user-attachments/assets/49fc81ee-e0f2-4ed4-8a3a-ae234ba3c306" />


## Step 2: Test and harden your TLS Server

On the [Qualys SSL Lab](https://www.ssllabs.com/ssltest/)site, enter the Public DNS  name of your server, (e.g. https://ec2-54-210-91-192.compute-1.amazonaws.com/) 

After about two minutes, you receive a grade (from A to F) for your site and a detailed breakdown of the findings.

Though the overview shows that there are Trust issues as you used a self-signed certificate - the rest of the configuration is mostly sound. The detailed report may flag several potential problems, such as WEAK algorithms. 

**To correct and future-proof the TLS configuration**

1. Open the configuration file /etc/httpd/conf.d/ssl.conf in a text editor and make sure that the following line is commented out (with '#' in the beginning).

> #SSLProtocol all -SSLv3

2. Add the following directive:

> SSLProtocol -all +TLSv1.2 +TLSv1.3

This directive explicitly disables SSL versions 2 and 3, as well as TLS versions 1.0 and 1.1. The server now refuses to accept encrypted connections with clients using anything except TLS 1.2 or TLS 1.3. The verbose wording in the directive conveys more clearly, to a human reader, what the server is configured to do.

**Note**

Disabling TLS versions 1.0 and 1.1 in this manner blocks a small percentage of outdated web browsers from accessing your site.

**To modify the list of allowed ciphers**

1. In the configuration file /etc/httpd/conf.d/ssl.conf, find the section with the SSLCipherSuite directive and comment out the existing line by entering "#" at the beginning of the line.

> #SSLCipherSuite PROFILE=SYSTEM

2. Specify explicit cipher suites and a cipher order that prioritizes forward secrecy and avoids insecure ciphers. The SSLCipherSuite directive used here is based on output from the [Mozilla SSL Configuration Generator](https://mozilla.github.io/server-side-tls/ssl-config-generator/), which tailors a TLS configuration to the specific software running on your server. (For more information, see Mozilla's useful resource [Security/Server Side TLS](https://wiki.mozilla.org/Security/Server_Side_TLS).) First determine your Apache and OpenSSL versions by using the output from the following commands.

> [ec2-user ~]$ yum list installed | grep httpd 

> [ec2-user ~]$ yum list installed | grep openssl

For example, if the returned information is Apache 2.4.34 and OpenSSL 1.0.2, we enter this into the generator. If you choose the "modern" compatibility model, this creates an SSLCipherSuite directive that aggressively enforces security but still works for most browsers. If your software doesn't support the modern configuration, you can update your software or choose the "intermediate" configuration instead.

> SSLCipherSuite ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:

> ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:

> ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256

The selected ciphers have ECDHE in their names, an abbreviation for Elliptic Curve Diffie-Hellman Ephemeral . The term ephemeral indicates forward secrecy. As a by-product, these ciphers do not support RC4.

We recommend that you use an explicit list of ciphers instead of relying on defaults or terse directives whose content isn't visible.

Copy the generated directive into /etc/httpd/conf.d/ssl.conf.
(Only the SSLCipherSuite part)

Note
Though shown here on several lines for readability, the directive must be on a single line when copied to /etc/httpd/conf.d/ssl.conf, with only a colon (no spaces) between cipher names.

3. After completing both of these procedures, save the changes to /etc/httpd/conf.d/ssl.conf and restart Apache.

4. Test your server again on [Qualys SSL Labs](https://www.ssllabs.com/ssltest/), you may see that some of the warnings are gone (might want to Clear cache). If the score was already A and does not change much, that is also okay. Note that default configuration does not always yield an A.

5. **Submit: Screenshot of your Qualys SSL Lab Report**

<img width="1132" height="792" alt="image" src="https://github.com/user-attachments/assets/9302bede-126f-4951-89ca-8e19e34a68b9" />


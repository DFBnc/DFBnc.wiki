#  SSL listen hosts

## Introduction

DFBnc allows for SSL Listen Hosts aswell as normal plain-text Listen Hosts. This allows you to encrypt your bouncer connection, without needing to use SSH Tunneling, this quick guide shows you how.

DFBnc supports loading certificates from a Java Key Store, or from PEM files.

## Option 1: Keys and KeyStores

### Generating the keystore

Before you can use SSL Listen Hosts, you need to setup a key and keystore. This can be done by running something like the following command:

```
keytool -genkey -validity 365 -keystore "keystore.ks" -storepass "somePassword" -keypass "somePassword" \
     -alias "default" -dname "CN=Dataforce's Bouncer, OU=BNC, O=Dataforce, L=Manchester, S=Manchester, C=GB"
```

This will attempt to create a new KeyStore called keystore.ks with the password of "storePassword" (or open an existing keystore with the same name/pass) and then It will create a new key called "default" with the password "keyPassword" and the details provided in dname. The key will be valid for 365 days (1 year).

This creates a self-signed certificate (non self-signed certs are beyond the scope of this guide) which some IRC Clients might complain about, however they should still accept the certificate and it doesn't stop your session being encrypted.

### Bouncer Configuration

Once you have done this, you need to setup your bouncer config. This is done by adding 3 new entries to DFBnc.conf:

```
ssl:
  keystore=keystore.ks
  storepass=somePassword
  keypass=somePassword
```

Your keystore will need to be in the working directory or you will need to supply a full path.

## Option 2: PEM files

If you have PEM files (for example from an ACME client), you can avoid using a Java Key Store altogether and simply tell DFBnc where to find them. This is done by adding 3 new entries to the DFBnc.conf:

```
ssl:
  source=pem
  certificatefile=/path/to/cert.pem
  privatekeyfile=/path/to/key.pem
```

## Configuring DFBnc

Once one of the two options above is complete DFBnc is ready to allow SSL Listenhosts, simply prepend the port in general.listenhost with a + to make the host ssl.

This would create 2 listen hosts, 1 non-ssl (port 33262) and 1 ssl (port 33263) both listening on all interfaces:

```
general:
  listenhost=0.0.0.0:33262\n0.0.0.0:+33263
```
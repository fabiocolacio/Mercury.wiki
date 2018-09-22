The Mercury server requires that you have a valid SSL certificate and key so that client communications with the server will be encrypted.

If this is a public-facing server, you may want to get a certificate through a certificate authority. There *do* exist certificate authorities that provide certificates for free, such as [Let's Encrypt](https://letsencrypt.org/).

Alternatively, you can create a self-signed certificate and key using the ``openssl`` command.

## Deploying a Self-Signed Certificate

To create a 2048-bit RSA key, named ``server.key``, simply issue the command:

```
$ openssl genrsa -out server.key 2048
```

In order to create the self-signed certificate associated with that key (valid for 1 year), issue the following command:

```
$ openssl req -new -x509 -sha256 -key server.key -out server.crt -days 365
```

You will now have a key ``server.key`` and a certificate ``server.crt`` in your current working directory.

## Deploying a Let's Encrypt Certificate

The easiest way to deploy a free Let's Encrypt certificate is with the Certbot ACME client.

If your server runs Ubuntu 16.04, install certbot with:

```
$ sudo apt-get update
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository ppa:certbot/certbot
$ sudo apt-get update
$ sudo apt-get install certbot 
```

Then get the certificate:

```
$ sudo certbot certonly -d exampledomain.com -d www.exampledomain.com
```

Now, in your ``config.toml`` for ``mercury-server``, set ``ConfigFile`` to the location of your new ``fullchain.pem`` file, and ``KeyFile`` to the location of your ``privkey.pem`` file.

Specify the domains pointing to your server (if any) with the ``-d`` flag as shown above.

Instructions for more platforms can be found at the [Certbot website](https://certbot.eff.org/).

There are other ACME clients compatible with Let's Encrypt in case you don't want to use Certbot. More information can be found at the [Let's Encrypt website](https://letsencrypt.org/getting-started/).
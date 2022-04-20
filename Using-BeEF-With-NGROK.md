### How do I configure BeEF with ngrok?

[Download ngrok](https://ngrok.com/), then tunnel your BeEF port (default: `3000`):

This can be achieved with the following command, which tells ngrok to open a tunnel from port `80` on the public server to port `3000` on your local host.

```
$ ngrok http 3000
```

Specify the public domain name `beef.http.public` and public port `beef.http.public_port` in `config.yaml`:

```yaml
        debug: false # Will print verbose message in BeEF console
        host: "localhost" # IP address of the web server
        port: "3000" # Port of the web server

        public: 
            host: "<your-id>.ngrok.io"      # public hostname/IP address
            port: "443"
            https: true

        # Reverse Proxy / NAT
        # If you want BeEF to be accessible behind a reverse proxy or NAT,
        #   set both the publicly accessible hostname/IP address and port below:
        # NOTE: Allowing the reverse proxy will enable a vulnerability where the ui/panel can be spoofed
        #   by altering the X-FORWARDED-FOR ip address in the request header.
        allow_reverse_proxy: true
```

You should then be able to access BeEF using the following URL:

```
https://<your-id>.ngrok.io/ui/panel
```

You'll need to restart BeEF after making changes to the configuration file. These changes to the configuration file are used to generated the BeEF hook JavaScript file. As a result, if you leave a hooked page open during configuration, you will need to refresh the page after applying these changes in order to update the hook.

### Can I use a domain name instead of IP address for the BeEF hook?

Yes! Simply specify the public domain name and port in `beef.http.public` and `beef.http.public_port` respectively in `config.yaml`.
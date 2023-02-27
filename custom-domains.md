## Local Testing

Configure a `Chain` in the database to use a custom domain (via the `custom_domain` column) at `whateveryouwant.com`.

Add an entry to /etc/hosts:
```
127.0.0.1 whateveryouwant.com
```

Run a local SSL proxy:
```
npm install -g local-ssl-proxy
local-ssl-proxy --source 443 --target 8080
```

Go to https://whateveryouwant.com and verify that it loads as expected (you might need to bypass the cert restrictions).

## Heroku

1. Go to heroku > settings > custom domain section
1. get [whatever].herokudns.com ⇒ then "use wherever"
1. (must) wait for ACM status to be “ready or green check”
1. if that’s taking a while, just delete the record, and re add it (the use Let’s Encrypt) 
1. it may take some time

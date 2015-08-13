The Explorer permits [downloads as DarwinCore Archives](Download-Result) for the results of queries.
To enable this feature in your installation you need to follow these steps.

* Create a folder in your filesystem to keep the generated content. The system user running Tomcat must have write access to this folder.
* You need to configure your Apache server to serve your download files directly and bypass Tomcat.
* Have access to a SMTP server to send emails.
* Adjust the Explorer configuration accordingly.

## Configuring Apache
You should already have an entry in your Apache configuration to proxy the requests to Tomcat.
```config
<VirtualHost *:80>
...
#let apache directly serve the download files
...
ServerName my.cooldomain.net
Alias /downloads /var/www/myexplorerdata/downloads
...
#tell the proxy to ignore /downloads
ProxyPass /downloads/ !
```

## Download Results related configuration
### `email.hashAddress`
Should a hash of the email be stored in the database or the email in plain text?
### `email.salt`
If you choose to store a hash, you can optionally give a [salt](https://en.wikipedia.org/wiki/Salt_(cryptography)) to ensure secure storage. Addresses are used to gather statistics; we primarily want to determine the number of unique download events per email address without knowing the address itself. Note that once you choose your salt, it should not be changed.
### `email.templateFolder`
You may wish to optionally overwrite the location of the Freemaker templates used to generate the email messages. This is useful if you want to have your own templates.
### `searchServiceConfig.generatedContentFolder`
Folder in which generated content (download) should be stored. This should match what is used in the Apache configuration but it could be a subfolder. In our example it would be `/var/www/myexplorerdata/downloads/`.
### `searchServiceConfig.publicDownloadURL`
Public facing URL allowing access to generated content. This should be the full URL matching what is used in the Apache configuration. In our example it would be `http://my.cooldomain.net/downloads/`.
### `searchServiceConfig.emailFrom`
Email address used in `From:` for email messages.

back to [Installation Guide](Installation-Guide)
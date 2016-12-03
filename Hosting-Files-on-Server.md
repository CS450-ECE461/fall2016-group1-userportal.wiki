Our instance is running the `httpd` service allowing the server to be used as an Apache web server on port `80`.
The service can be started with `sudo service httpd start` and stopped with `sudo service httpd stop`.

The public html folder on the server is in the `/var/www/http` directory.

To SFTP into the instance you need the SSL certificate from Slack (userportal.pem)

For FileZilla:
* `Edit (Preferences)` > `Connection` > `SFTP`
* Click `Add key file...` and add the certificate
* Set up a new connection with the following settings
 * **Host:** Public Domain or IP of the instance (see [Connecting to AWS Linux Instance](https://github.com/CS450-ECE461/fall2016-group1-userportal/wiki/Connect-to-AWS-Linux-Instance))
 * **Protocol:** SFTP
 * **Logon Type:** Normal
 * **User:** `ec2-user`
 * No Password
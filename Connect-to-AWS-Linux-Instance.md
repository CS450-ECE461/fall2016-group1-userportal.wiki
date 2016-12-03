Get the SSL certificate file from Slack. (userportal.pem)

SSH into the instance as `ec2-user` using the certificate.

Public IP: `52.201.233.197` or Public Domain: `ec2-52-201-233-197.compute-1.amazonaws.com`

```
ssh -i userportal.pem ec2-user@52.201.233.197
```
Some users are reporting they are Unable to change Time on Ubuntu servers. 

Please open an SSH session to the server. Sudo to root. 

```bash
# Rocky, CentOS/ RHEL
cd /var/www/html
chown -R apache rconfig
```

```bash
#Ubuntu
cd /var/www/html
chown -R www-data:www-data rconfig
```

Refresh the web UI by using the following `CTRL + SHIFT + r`

You should be able to change the time now. 
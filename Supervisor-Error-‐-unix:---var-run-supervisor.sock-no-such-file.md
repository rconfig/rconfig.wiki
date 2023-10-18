Sometimes, when installing rConfig Core, you will get an error from supervisor similar to the below. 

When I run ./setup_supervisor.sh it says

root@server:/var/www/html/rconfig# ./setup_supervisor.sh                  
ln: failed to create symbolic link '/etc/supervisor/conf.d/horizon_supervisor.conf': File exists
unix:///var/run/supervisor.sock no such file

This error can mean several things. But first check the history of supervisor trying to start. 

```bash
systemctl status supervisor
```

If horizon has not started, the next thing to do is try to start horizon manually (this is essentially what is in the conf script that rConfig copies over to the supervisor directory) and see what errors are returned. 

```bash
cd /var/www/html/rconfig
php artisan horizon
```

Based on the output here, you may see any number of issues including .env misconfiguration or other setup issues. 


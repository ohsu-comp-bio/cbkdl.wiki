## Contents:
- [General Steps for Debugging](#steps)
- [Inotify errors](#inotify)

## General Steps for Debugging <a name="steps"></a>
This section describes some of the basic steps often taken to debug an instance. Please keep in mind each instance is configured slightly differently. The examples may be specific for a given instance, but the same general steps can still be done.

__*What do the logs say?*__  

In most cases, the answer to the problem is captured in the logs. The galaxy logs are written in the galaxy root directory or `log` subdirectory. The log files will be named: `uwsgi.log`, `zergling*.log`, `toolshed.log`, `handler*.log`. 

In rare cases, the galaxy logs may not capture an error that is occurring. For example, if nginx cannot find static content, the error usually appears in the nginx logs instead. For `galaxy2`, the nginx logs can be found at `/var/log/nginx/*.log`

__*What processes are running*__  

Check the running processes to make sure they ones you expect are running. Sometimes a process will go into uninterruptible sleep (D). Some processes also just take a long time to run (thanks Lustre).

```
ps aux | grep galaxyu
```

__*Are the resources oversubscribed?*__  

Check general usage: `htop`  
Check the RAM: `free -h`  
Check the disk space `df -h`  
Check the galaxy quota: `lfs quota -h -g galaxy /home/exacloud/lustre1`

__*Have you tried turning it off and turning it back on again?*__  

No, seriously. Have you tried restarting the galaxy instance or rebooting the VM?  

The galaxy processes are managed supervisor (for all instances). In the simplest configuration, the instance can be restarted by running:
```
sudo supervisorctl restart galaxy:
```
The VM can be rebooted by running:
```
sudo reboot
```

## Inotify Errors <a name="inotify"></a>
Example error 
```
File "/galaxy/.venv/local/lib/python2.7/site-packages/watchdog/observers/inotify_c.py", line 415, in _raise_error
    raise OSError("inotify instance limit reached")
    raise OSError("inotify instance limit reached")
OSErrorOSError: : inotify instance limit reachedinotify instance limit reached
```
This error is indicating the number of files that can be monitored (by the watchdog) has reached its limit. The watchdog watches changes made to the files in the `tools` directory. Thus as more tools are added, more files will be monitored.

To check the max number of watches or instances:
```
cat /proc/sys/fs/inotify/max_user_watches
cat /proc/sys/fs/inotify/max_user_instances
```
To temporarily modify the max number of watches or instances:
```
sudo sysctl fs.inotify.max_user_watches=256
sudo sysctl fs.inotify.max_user_instances=256
```
To permanently modify the max number of watches or instances:
```
echo fs.inotify.max_user_watches=256 | sudo tee -a /etc/sysctl.conf
echo fs.inotify.max_user_instances=256 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```
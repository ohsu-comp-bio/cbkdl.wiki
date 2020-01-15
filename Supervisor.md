# Contents
- [Using Supervisor](#supervisor)
- [Using Supervisor with Zerg mode](#zerg)

# <a name="supervisor"></a> Using Supervisor 
## Using supervisor under basic configuration

Below are some helpful commands under a basic galaxy configuration (uWSGI all-in-one; no handlers; etc). To start a galaxy instance:
```
sudo supervisorctl start galaxy:
```
Similarly, to stop a galaxy instance:
```
sudo supervisorctl stop galaxy:
```
Finally to restart a galaxy instance:
```
sudo supervisorctl restart galaxy:
```
To checking the status of processes controlled by supervisor:
```
sudo supervisorctl status
```

## <a name="zerg"></a> Using Supervisor with Zerg configuration
On Startup, the zerg master process (zergpool) and one of the zerglings (default zergling0) will automatically start up. If there are any problems where a manual start is required, the `zergpool` should be started first followed by a zergling.
```
sudo supervisorctl start galaxy:zergpool
sudo supervisorctl start galaxy:zergling0
```
To initiate a rolling restart, start the inactive zergling. For example:
```
# supervisorctl status
galaxy:zergling0                 EXITED
galaxy:zergling1                 RUNNING
galaxy:zergpool                  RUNNING
nginx                            RUNNING

# supervisorctl start galaxy:zergling0
```
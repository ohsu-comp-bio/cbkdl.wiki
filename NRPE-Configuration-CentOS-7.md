The following process was performed for the three servers attached to sequencers at KDL.

### Install Packages:
`sudo yum install epel-release`

`sudo yum install nrpe nagios-plugins-all`

### Edit /etc/nagios/nrpe.cfg:
`allowed_hosts=127.0.0.1,<YOUR NAGIOS SERVER IP>`

`dont_blame_nrpe=1` (This was necessary for our configuration, but is considered a potential security hazard)

`log_file=/var/log/nrpe.log` (Change this if you want, otherwise logs go to /var/log/messages)

### Plugins:
Define plugins to be utilized, by adding additional config file to nrpe.cfg include_dir (/etc/nrpe.d/nrpe-basic-services.cfg for us).  You can also look at the bottom of nrpe.cfg and uncomment any plugins you wish to activate.

### Start Service:
`sudo systemctl start nrpe.service`

`sudo systemctl enable nrpe.service`

### Open Ports (if necessary):
`sudo firewall-cmd --zone=public --add-port=5666/tcp --permanent`

`sudo firewall-cmd --reload`

### Service Config
Make sure to add the services you want in to `/etc/nrpe.d`. Ours go in a file called `nrpe-basic-services.cfg`.

### Additional Resources:
[Nagios Core Installing on CentOS 7](https://assets.nagios.com/downloads/nagioscore/docs/Nagios-Core-Installing-On-Centos7.pdf)

[Monitor Your Servers on CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-install-nagios-4-and-monitor-your-servers-on-centos-7)


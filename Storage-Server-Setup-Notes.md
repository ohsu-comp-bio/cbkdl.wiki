Khan has notes covering CentOS setup, and samba. (How To Build a Storage Server - letaw edits.docx)

NRPE config

SCL config

put galaxy_wf_gen files in /usr/local/bin

pip install requests

pip install pysam

wget https://files.pythonhosted.org/packages/e4/d3/ad4388ca60de7b220d89df32c96a8d4e7b96d53ccf02ad390d7255220ebd/getent-0.2.tar.gz

tar xvzf getent-0.2.tar.gz

edit setup.py (change file to open, yum version does not install)

python setup.py install

### clamav

yum install clamav clamd

emacs freshclam.conf 

uncomment `UpdateLogFile /var/log/freshclam.log`

freshclam

emacs /etc/clamd.d/scan.conf 

uncomment LogFile /var/log/clamd.scan

mkdir /var/log/clamd_scan (why?)

### ACC requests

rsyncd profiles recognized IPs

possible firewall issues

### Testing

replicate TEST directory, attempt to start workflows to cgd_next




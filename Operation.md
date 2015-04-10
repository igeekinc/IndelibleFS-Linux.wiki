# Linux Operation

## Log files
Log files are kept in /var/log/indelible/indelibleFSLogs

## Configuration
Configuration files are in /etc/indelible/com.igeekinc.indelible

## Startup scripts

###Upstart systems

Main IndelibleFS server

/etc/init/indeliblefs.conf

Starting:

`start indeliblefs`

Stopping:

`stop indeliblefs`

Replication Manager

/etc/init/indeliblerepm.conf

Starting

`start indeliblerepm`

Stopping

`stop indeliblerepm`



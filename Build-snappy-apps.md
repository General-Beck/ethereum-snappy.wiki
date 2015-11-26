## Build snappy
Dependencies:
```
sudo add-apt-repository ppa:snappy-dev/snapcraft-daily
sudo add-apt-repository ppa:snappy-dev/tools
sudo apt-get update  
sudo apt-get upgrade  
sudo apt-get install snappy-tools bzr snapcraft ibgmp3-dev golang snapcraft aufs-tools ubuntu-core-security-utils
```
To build snappy apps use ``snappy build`` in apps directory.

Advanched about security 
https://developer.ubuntu.com/en/snappy/guides/security-policy/
https://wiki.ubuntu.com/SecurityTeam/Specifications/SnappyConfinement
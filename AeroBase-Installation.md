## Omnibus package installation (recommended)
We recommend installing the Omnibus package instead of installing [AeroBase](https://github.com/aerobase/unifiedpush-server) from source. Omnibus AeroBase takes just 2 minutes to install and is packaged in the popular [deb](http://ups.c-b4.com/ups/packages/) and [rpm](http://ups.c-b4.com/ups/packages/) formats. Compared to an installation from source, the Omnibus package is faster to install and upgrade, more reliable to upgrade and maintain, and it shortens the response time for our subscribers' issues. A package contains AeroBase and all its dependencies (Nginx, PostgreSQL, Wildfly, AeroGear, KeyCloak, Cassandra, etc.), it can be installed without an internet connection. For troubleshooting and configuration options please see the [Omnibus AeroBase Configuration](https://github.com/aerobase/unifiedpush-server/wiki/AeroBase-Configuration).

## Install AeroBase 
Since an installation from source is a lot of work and error prone we strongly recommend the fast and reliable Omnibus package installation (deb/rpm).

[Download the packages](https://bintray.com/aerobase)

### Install and configure the necessary dependencies
#### CentOS/RHEL/Fedora 
On Centos 6 and 7, the commands below will also open HTTP and SSH access in the system firewall.

    sudo yum install java-1.8.0-openjdk python
    sudo firewall-cmd --permanent --add-service=http

#### Debian/Ubuntu

    apt-get install openjdk-8-jdk python

### Add the Unifiedpush package server and install the package

    curl -LJO http://ups.c-b4.com/ups/packages/el/7/unifiedpush-server-XXX.rpm
    sudo rpm -i keycloak-server-XXX.rpm
    sudo rpm -i unifiedpush-server-XXX.rpm

## Configure and start Unifiedpush Server
    sudo unifiedpush-ctl reconfigure

### After Installation 
Your AeroBase instance should reachable over HTTP at the IP or hostname of your server. You can login as an admin user with **username:** admin and **password:** 123.

### Configuration Options 
See [https://github.com/aerobase/unifiedpush-server/wiki/AeroBase-Configuration](https://github.com/aerobase/unifiedpush-server/wiki/AeroBase-Configuration)

## Operating Systems
### Supported Unix distributions

* Ubuntu
* Debian
* CentOS
* Red Hat Enterprise Linux (please use the CentOS packages and instructions)
* Fedora
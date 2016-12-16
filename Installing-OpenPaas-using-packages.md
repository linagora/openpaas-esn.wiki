Installing OpenPaas on a server is very easy using provided system packages.  
This installation method is currently only supported on _Debian Jessie_ and _RHEL 7_ (or its community companion _CentOS 7_)

# Setup the target machine

## Hostname

Make sure the target machine has a fully-qualified hostname defined by running this command as _root_:

```bash
hostnamectl
```

If the _hostname_ field is not fully qualified, update your hostname using the following command:

```bash
hostnamectl set-hostname openpaas.local
```

## Bootstrap the installation

We provide a small bootstrap script to quickly setup the required repositories on the machine you will install OpenPaas on. To use it, simply run, as _root_:

```bash
wget -qO - get.open-paas.org | bash
```

or

```bash
curl -s get.open-paas.org | bash
```

depending on the availability of either `wget` or `curl` on your system.

# Install packages

Once the bootstrap script has run, you can install the required packages.

## On Debian

As _root_, run:

```bash
apt-get remove -y exim*
apt-get install -y openpaas openpaas-davserver openpaas-james
```

Removing the default mail transfer agent (_exim_) is required because OpenPaas comes with a full-featured mail server that also serves as a MTA.

## On RHEL or CentOS

As _root_, run:

```bash
yum install -y openpaas openpaas-davserver openpaas-james
```

## Enable services

Depending on your platform, services might or might not be automatically enabled on boot and also might or might not be started after the installation.  
To make sure this is the case, run the following commands as _root_:

## On Debian

```bash
systemctl enable {mongod,elasticsearch,cassandra,redis-server,rabbitmq-server,nginx,openpaas}
systemctl start {mongod,elasticsearch,cassandra,redis-server,rabbitmq-server,nginx,openpaas}
```

## On RHEL or CentOS

```bash
systemctl enable {mongod,elasticsearch,cassandra,redis,rabbitmq-server,nginx,openpaas}
systemctl start {mongod,elasticsearch,cassandra,redis,rabbitmq-server,nginx,openpaas}
```

# Initialize OpenPaas

To create a domain and your first administrator, run the following command as the _openpaas_ user or as _root_:

```bash
opctl init -e admin@openpaas.local
```

# Enjoy

OpenPaas is installed using the `openpaas.local` hostname by default, meaning you must access it using this hostname. To do this, add the following line to your `/etc/hosts` file (unless you can make openpaas.local resolve to the machine's IP address using a DNS server):

```bash
x.x.x.x openpaas.local davserver.openpaas.local james.openpaas.local
```

You can then open a compatible browser to `http://openpaas.local` and login using _admin@openpaas.local_ with password _admin_.
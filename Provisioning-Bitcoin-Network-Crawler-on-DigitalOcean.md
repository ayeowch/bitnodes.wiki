The steps below were taken to setup a droplet on DigitalOcean to run [khepri.py](https://github.com/ayeowch/bitnodes/blob/master/khepri.py) continuously. As of December 9, 2013, the setup together with the default [khepri.conf](https://github.com/ayeowch/bitnodes/blob/master/khepri.conf) is capable of completing full crawl (first iteration) of the entire Bitcoin network in less than 5 minutes and captures close to 10,000 reachable Bitcoin nodes.

## Create Droplet

    512MB Ram, 20GB SSD Disk, New York 2, Debian 7.0 x64

## Initial Login

    ssh -i <ROOT_SSH_KEY> root@<IP_ADDRESS>

## Add User

    adduser <USERNAME>
    adduser <USERNAME> sudo
    mkdir -p /home/<USERNAME>/.ssh
    chmod 700 /home/<USERNAME>/.ssh
    vi /home/<USERNAME>/.ssh/authorized_keys
    chmod 600 /home/<USERNAME>/.ssh/authorized_keys
    chown -R <USERNAME>:<USERNAME> /home/<USERNAME>/.ssh

## Update /etc/ssh/sshd_config

    Port <PORT>
    LoginGraceTime 60
    PermitRootLogin no
    AllowUsers <USERNAME>
    PasswordAuthentication no

## Update /etc/sysctl.conf

    fs.file-max=1000000

## Update /etc/security/limits.conf

    * soft nofile 1000000
    * hard nofile 1000000

## Update Packages

    apt-get update
    apt-get upgrade

## Create Swap

    swapon -s
    dd if=/dev/zero of=/swapfile bs=1024 count=4096k
    mkswap /swapfile
    swapon /swapfile
    vi /etc/fstab
        /swapfile none swap sw 0 0
    swapon -s
    chown root:root /swapfile
    chmod 0600 /swapfile

## Reboot Droplet

    reboot

## Install Packages

    sudo apt-get -y install build-essential python-dev tcl

## Install Redis

    wget http://download.redis.io/releases/redis-2.8.2.tar.gz
    tar xzf redis-2.8.2.tar.gz
    cd redis-2.8.2
    make
    make test
    sudo make install
    cd utils
    sudo ./install_server.sh
    sudo vi /etc/redis/6379.conf
        bind 127.0.0.1
        rdbcompression no
        rdbchecksum no

## Install Requests

    wget https://pypi.python.org/packages/source/r/requests/requests-2.1.0.tar.gz
    tar xzf requests-2.1.0.tar.gz
    cd requests-2.1.0
    python setup.py build
    sudo python setup.py install

## Install Gevent

    wget https://pypi.python.org/packages/source/g/gevent/gevent-1.0.tar.gz
    tar xzf gevent-1.0.tar.gz
    cd gevent-1.0
    python setup.py build
    sudo python setup.py install

## Install Greenlet

    wget https://pypi.python.org/packages/source/g/greenlet/greenlet-0.4.1.zip
    unzip greenlet-0.4.1.zip
    cd greenlet-0.4.1
    python setup.py build
    sudo python setup.py install

## Install Redis Python Package

    wget https://pypi.python.org/packages/source/r/redis/redis-2.8.0.tar.gz
    tar xzf redis-2.8.0.tar.gz
    cd redis-2.8.0
    python setup.py build
    sudo python setup.py install

## Launch VPS

    RamNode OpenVZ VPS 1024MB SVZ Debian 7 32-bit (Atlanta, US)

## Initial Login

    ssh root@_IP_ADDRESS_
        _PASSWORD_

## Change Password

    passwd
        _PASSWORD_

## Configure Locales

    dpkg-reconfigure locales
        en_US.UTF-8 UTF-8
        en_US.UTF-8

## Configure Timezone

    dpkg-reconfigure tzdata
        None of the above
        UTC

## Update Packages

    apt-get update; apt-get upgrade

## Install Packages

    apt-get install vim lsof sudo unzip

## Add User
    adduser _USERNAME_
        _PASSWORD_
    adduser _USERNAME_ sudo
    mkdir -p /home/_USERNAME/.ssh; chmod 700 /home/_USERNAME/.ssh
    vi /home/_USERNAME/.ssh/authorized_keys
        _PUBLICKEY_
    chmod 600 /home/_USERNAME/.ssh/authorized_keys; chown -R _USERNAME:_USERNAME /home/_USERNAME/.ssh

## Update /etc/profile

    HISTFILE=~/.bash_history
    HISTSIZE=100000
    HISTFILESIZE=10000000
    HISTIGNORE=""
    HISTCONTROL=""
    readonly HISTFILE
    readonly HISTSIZE
    readonly HISTFILESIZE
    readonly HISTIGNORE
    readonly HISTCONTROL
    export HISTFILE HISTSIZE HISTFILESIZE HISTIGNORE HISTCONTROL
    TMOUT=3600
    readonly TMOUT
    export TMOUT

## Update /home/_USERNAME_/.bashrc

    #HISTCONTROL=ignoreboth
    #HISTSIZE=1000
    #HISTFILESIZE=2000
    alias la='ls -la'
    alias cpu="watch -n 3 'ps -eo pid,pcpu,rss,user,args --sort -pcpu | head -n 50'"
    alias c=clear

## Update /etc/ssh/sshd_config

    Port _PORT_
    LoginGraceTime 60
    PermitRootLogin no
    AllowUsers _USERNAME_
    PasswordAuthentication no

## Update /etc/sysctl.conf

    net.core.rmem_max=16777216
    net.core.wmem_max=16777216
    net.ipv4.tcp_rmem=8192 87380 16777216
    net.ipv4.tcp_wmem=8192 87380 16777216
    net.ipv4.ip_local_port_range=5000 65000
    net.core.netdev_max_backlog=10000
    net.ipv4.tcp_tw_reuse=1
    net.ipv4.tcp_fin_timeout=15
    net.core.somaxconn=8192
    fs.file-max=1000000

## Update /etc/network/interfaces.tail

    up ifconfig venet0 txqueuelen 1000

## Update /etc/security/limits.conf

    * soft nofile 1000000
    * hard nofile 1000000

## Reboot VPS

    reboot

## Normal User Login

    ssh -p _PORT_ -i _PRIVATEKEY_ _USERNAME_@_IP_ADDRESS_

## Install Packages

    sudo apt-get -y install build-essential python-dev tcl rsync

## Install Redis

    cd; wget http://download.redis.io/releases/redis-2.8.3.tar.gz
    tar xzf redis-2.8.3.tar.gz; cd redis-2.8.3; make; make test; sudo make install
    sudo vi /etc/init.d/redis_6379
    *******************************************************************************
    #/bin/sh
    EXEC=/usr/local/bin/redis-server
    CLIEXEC=/usr/local/bin/redis-cli
    PIDFILE=/var/run/redis_6379.pid
    CONF="/etc/redis/6379.conf"
    REDISPORT="6379"

    case "$1" in
        start)
            if [ -f $PIDFILE ]
            then
                echo "$PIDFILE exists, process is already running or crashed"
            else
                echo "Starting Redis server..."
                $EXEC $CONF
            fi
            ;;
        stop)
            if [ ! -f $PIDFILE ]
            then
                echo "$PIDFILE does not exist, process is not running"
            else
                PID=$(cat $PIDFILE)
                echo "Stopping ..."
                $CLIEXEC -p $REDISPORT shutdown
                while [ -x /proc/${PID} ]
                do
                    echo "Waiting for Redis to shutdown ..."
                    sleep 1
                done
                echo "Redis stopped"
            fi
            ;;
        *)
            echo "Please use start or stop as first argument"
            ;;
    esac
    *******************************************************************************
    sudo update-rc.d redis_6379 defaults
    sudo vi /etc/redis/6379.conf
        bind 127.0.0.1
        rdbcompression no
        rdbchecksum no

## Install Requests

    cd; wget --no-check-certificate https://pypi.python.org/packages/source/r/requests/requests-2.1.0.tar.gz
    tar xzf requests-2.1.0.tar.gz; cd requests-2.1.0; python setup.py build; sudo python setup.py install

## Install Gevent

    cd; wget --no-check-certificate https://pypi.python.org/packages/source/g/gevent/gevent-1.0.tar.gz
    tar xzf gevent-1.0.tar.gz; cd gevent-1.0; python setup.py build; sudo python setup.py install

## Install Greenlet

    cd; wget --no-check-certificate https://pypi.python.org/packages/source/g/greenlet/greenlet-0.4.1.zip
    unzip greenlet-0.4.1.zip; cd greenlet-0.4.1; python setup.py build; sudo python setup.py install

## Install Redis Python Package

    cd; wget --no-check-certificate https://pypi.python.org/packages/source/r/redis/redis-2.8.0.tar.gz
    tar xzf redis-2.8.0.tar.gz; cd redis-2.8.0; python setup.py build; sudo python setup.py install

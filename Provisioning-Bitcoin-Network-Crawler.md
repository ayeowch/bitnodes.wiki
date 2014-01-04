## Launch VPS

    RamNode OpenVZ SSD VPS (SVZ v2) 2048MB SVZ Debian 7 32-bit  (Atlanta, US)

## Initial Login

    ssh root@[IP_ADDRESS]
        [PASSWORD]

## Change Password

    passwd
        [PASSWORD]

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
    adduser [USERNAME]
        [PASSWORD]
    adduser [USERNAME] sudo
    mkdir -p /home/[USERNAME]/.ssh; chmod 700 /home/[USERNAME]/.ssh
    vi /home/[USERNAME]/.ssh/authorized_keys
        [PUBLICKEY]
    chmod 600 /home/[USERNAME]/.ssh/authorized_keys; chown -R [USERNAME]:[USERNAME] /home/[USERNAME]/.ssh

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

## Update /home/[USERNAME]/.bashrc

    #HISTCONTROL=ignoreboth
    #HISTSIZE=1000
    #HISTFILESIZE=2000
    alias la='ls -la'
    alias cpu="watch -n 3 'ps -eo pid,pcpu,rss,user,args --sort -pcpu | head -n 50'"
    alias c=clear

## Update /etc/ssh/sshd_config

    Port [PORT]
    LoginGraceTime 60
    PermitRootLogin no
    AllowUsers [USERNAME]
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

    ssh -p [PORT] -i [PRIVATEKEY] [USERNAME]@[IP_ADDRESS]

## Install Packages

    sudo apt-get -y install build-essential python-dev tcl rsync

## Install Redis

    cd; wget http://download.redis.io/releases/redis-2.8.3.tar.gz
    tar xzf redis-2.8.3.tar.gz; cd redis-2.8.3; make; make test
    cd utils; sudo bash install_server.sh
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
        maxclients 50000

## Install Python Packages

    cd; wget --no-check-certificate https://pypi.python.org/packages/source/r/requests/requests-2.1.0.tar.gz
    tar xzf requests-2.1.0.tar.gz; cd requests-2.1.0; python setup.py build; sudo python setup.py install

    cd; wget --no-check-certificate https://pypi.python.org/packages/source/g/gevent/gevent-1.0.tar.gz
    tar xzf gevent-1.0.tar.gz; cd gevent-1.0; python setup.py build; sudo python setup.py install

    cd; wget --no-check-certificate https://pypi.python.org/packages/source/g/greenlet/greenlet-0.4.1.zip
    unzip greenlet-0.4.1.zip; cd greenlet-0.4.1; python setup.py build; sudo python setup.py install

    cd; wget --no-check-certificate https://pypi.python.org/packages/source/r/redis/redis-2.8.0.tar.gz
    tar xzf redis-2.8.0.tar.gz; cd redis-2.8.0; python setup.py build; sudo python setup.py install

    cd; wget --no-check-certificate https://pypi.python.org/packages/source/p/pygeoip/pygeoip-0.3.0.tar.gz
    tar xzf pygeoip-0.3.0.tar.gz; cd pygeoip-0.3.0; python setup.py build; sudo python setup.py install

## Reboot VPS

    sudo reboot

## Normal User Login

    ssh -p [PORT] -i [PRIVATEKEY] [USERNAME]@[IP_ADDRESS]

## Launch khepri.py and horus.py

    cd; wget --no-check-certificate https://github.com/ayeowch/bitnodes/archive/master.zip
    unzip master.zip; cd bitnodes-master
    python -u khepri.py khepri.conf > khepri.out 2>&1 &
    python -u horus.py horus.conf > horus.out 2>&1 &

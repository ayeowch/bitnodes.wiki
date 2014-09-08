#### crawl.py
    [KEY]
    node:ADDRESS-PORT           field value
                                    field = 'state'
                                    value = '', 'up'

    height                      value = HEIGHT

    height:ADDRESS-PORT         value = HEIGHT (1 day TTL)

    elapsed                     value = ELAPSED (seconds)

    [SET]
    pending                     values = [(ADDRESS, PORT), ..]

#### ping.py
    [KEY]
    ping:ADDRESS-PORT:NONCE     field value (1 hour TTL)
                                    field = 'ping'
                                    value = TIMESTAMP (epoch in milliseconds)

    [SET]
    reachable                   values = [(ADDRESS, PORT, HEIGHT), ..]

    open                        values = [(ADDRESS, PORT), ..]

    opendata                    values = [(ADDRESS, PORT, VERSION, USER_AGENT, TIMESTAMP), ..]

    [CHANNEL]
    snapshot                    value = TIMESTAMP (epoch in seconds)

#### resolve.py
    [KEY]
    resolve:ADDRESS             field value (1 day +/- 2 hours TTL)
                                    field = 'hostname'
                                    value = HOSTNAME

                                    field = 'geoip'
                                    value = (CITY, COUNTRY, LATITUDE, LONGITUDE, TIMEZONE, ASN, ORG)

    [CHANNEL]
    resolve                     value = TIMESTAMP (epoch in seconds)

#### export.py
    [CHANNEL]
    export                      value = TIMESTAMP (epoch in seconds)

#### pcap.py
    [KEY]
    ping:ADDRESS-PORT:NONCE     field value (key must already exist, i.e. created by ping.py)
                                    field = 'pong'
                                    value = TIMESTAMP (epoch in milliseconds)

    [SORTED SET]
    inv:TYPE:HASH               score values (3 hours TTL)
                                    score = TIMESTAMP (epoch in milliseconds)
                                    values = [(ADDRESS, PORT), ..]

    [KEY]
    rinv:TYPE:HASH              value = TIMESTAMP (epoch in milliseconds)

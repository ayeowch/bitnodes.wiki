#### crawl.py
    [KEY]
    node:ADDRESS-PORT           field value
                                    field = 'state'
                                    value = '', 'up'

    height                      value = HEIGHT (most common height)

    height:ADDRESS-PORT         value = HEIGHT (1 day TTL)

    elapsed                     value = ELAPSED (seconds)

    [SET]
    pending                     values = [(ADDRESS, PORT), ..]

    [SORTED SET]
    nodes                       score value
                                    score = TIMESTAMP (epoch in seconds, max. 24 hours ago)
                                    value = REACHABLE_NODES

#### ping.py
    [LIST]
    ping:ADDRESS-PORT:NONCE     value = TIMESTAMP (epoch for ping in milliseconds, 3 hours TTL)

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
    rinv:TYPE:HASH              value = TIMESTAMP (epoch in milliseconds)

    [LIST]
    ping:ADDRESS-PORT:NONCE     value = TIMESTAMP (epoch for pong in milliseconds, key must already exist)

    rtt:ADDRESS-PORT            value = RTT (round-trip time in milliseconds, 3 hours TTL)

    [SORTED SET]
    inv:TYPE:HASH               score values (3 hours TTL)
                                    score = TIMESTAMP (epoch in milliseconds)
                                    values = [(ADDRESS, PORT), ..]

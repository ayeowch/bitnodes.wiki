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

#### chart.py
    [SET]
    t:m:last                    value = JSON

    [SORTED SET]
    t:m:timestamp               score value
                                    score = TICK (epoch in seconds)
                                    value = TICK:TIMESTAMP

    [CHANNEL]
    chart                       value = TICK (epoch in seconds)

#### pcap.py
    [SORTED SET]
    inv:TYPE:HASH               score values
                                    score = TIMESTAMP (epoch in milliseconds)
                                    values = [(ADDRESS, PORT), ..]

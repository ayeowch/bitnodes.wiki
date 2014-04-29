    [crawl.py]
        [KEY]
        node:ADDRESS-PORT           field value
                                        field = 'T'
                                        value = '', 'G'

        start_height                value = HEIGHT

        start_height:ADDRESS-PORT   value = HEIGHT

        elapsed                     value = ELAPSED (seconds)

        [SET]
        pending                     values = [(ADDRESS, PORT), ..]

    [ping.py]
        [KEY]
        start_height:ADDRESS-PORT   value = HEIGHT (1 hour TTL)

        [SET]
        reachable                   values = [(ADDRESS, PORT, START_HEIGHT), ..]

        open                        values = [(ADDRESS, PORT), ..]

        opendata                    values = [(ADDRESS, PORT, VERSION, USER_AGENT, TIMESTAMP), ..]

        [SORTED SET]
        inv:TYPE:HASH               score values
                                        score = TIMESTAMP (epoch in milliseconds)
                                        values = [(ADDRESS, PORT), ..]

        [CHANNEL]
        snapshot                    value = TIMESTAMP (epoch in seconds)

    [resolve.py]
        [KEY]
        resolve:ADDRESS             field value (1 day +/- 2 hours TTL)
                                        field = 'hostname'
                                        value = HOSTNAME

                                        field = 'geoip'
                                        value = (CITY, COUNTRY, LATITUDE, LONGITUDE, TIMEZONE, ASN, ORG)

        [CHANNEL]
        resolve                     value = TIMESTAMP (epoch in seconds)

    [export.py]
        [CHANNEL]
        export                      value = TIMESTAMP (epoch in seconds)

    [chart.py]
        [SET]
        t:m:last                    value = JSON

        [SORTED SET]
        t:m:timestamp               score value
                                        score = TICK (epoch in seconds)
                                        value = TICK:TIMESTAMP

        t:m:nodes                   score value
                                        score = TICK (epoch in seconds)
                                        value = TICK:NODES

        t:m:ipv4                    score value
                                        score = TICK (epoch in seconds)
                                        value = TICK:NODES

        t:m:ipv6                    score value
                                        score = TICK (epoch in seconds)
                                        value = TICK:NODES

        t:m:user_agent:USER_AGENT   score value
                                        score = TICK (epoch in seconds)
                                        value = TICK:NODES

        t:m:country:COUNTRY         score value
                                        score = TICK (epoch in seconds)
                                        value = TICK:NODES

        t:m:coordinate:COORDINATE   score value
                                        score = TICK (epoch in seconds)
                                        value = TICK:NODES

        t:m:org:ORG                 score value
                                        score = TICK (epoch in seconds)
                                        value = TICK:NODES

        t:m:join                    score value
                                        score = TICK (epoch in seconds)
                                        value = TICK:NODES

        t:m:leave                   score value
                                        score = TICK (epoch in seconds)
                                        value = TICK:NODES

        [CHANNEL]
        chart                       value = TICK (epoch in seconds)

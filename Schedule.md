#### 2013/14
- [[Q1] Dec 1, 2013 - Feb 28, 2014](#q1-december-1-2013---february-28-2014)
- [[Q2] Mar 1, 2014 - May 31, 2014](#q2-march-1-2014---may-31-2014)
- [[Q3] Jun 1, 2014 - Aug 31, 2014](#q3-june-1-2014---august-31-2014)
- [[Q4] Sep 1, 2014 - Nov 30, 2014](#q4-september-1-2014---november-30-2014)

#### 2014/15
- [[Q1] Dec 1, 2014 - Feb 28, 2015](#q1-december-1-2014---february-28-2015)
- [[Q2] Mar 1, 2015 - May 31, 2015](#q2-march-1-2015---may-31-2015)
- [[Q3] Jun 1, 2015 - Aug 31, 2015](#q3-june-1-2015---august-31-2015)
- [[Q4] Sep 1, 2015 - Nov 30, 2015](#q4-september-1-2015---november-30-2015)

#### Scheduled Tasks

#### [Q1] December 1, 2013 - February 28, 2014

##### 1. crawl.py (2013-11-24 - 2013-12-07) (2 weeks) (done)
- second generation Bitcoin network crawler
- switch to greenlets
- switch to redis store
- connect to nodes concurrently checking version response

##### 2. ipv6 (2013-12-15) (1 day) (done)
- add ipv6 support for crawl.py (update protocol.py)

##### 3. persistent connection (2013-12-08 - 2013-12-28) (3 weeks) (done)
- maintain open connection to reachable nodes

##### 4. host (2013-12-30) (1 day) (done)
- provision host for crawler
- provision host for chart

##### 5. chart (2013-12-31 - 2014-01-27) (4 weeks) (done)
- new public dashboard: http://crawl-88-198-62-174.bitnodes.io/ (to replace getaddr.bitnodes.io)
- provision new host for public site
- 24 hours live graph of nodes count
- country growth chart
- user agent growth chart

##### 6. map (2014-02-03 - 2014-02-16) (2 weeks) (done)
- show concentration at city level on the world map

##### 7. update getaddr.bitnodes.io (2014-02-22 - 2014-02-22) (1 day) (done)
- resolve getaddr.bitnodes.io to new server with real-time crawl data

#### [Q2] March 1, 2014 - May 31, 2014

##### 1. seed.bitnodes.io (2014-03-01 - 2014-03-07) (1 week) (done)
- provision new DNS seeder and publish long running nodes (A and AAAA records) using data from live crawl
  - pending pull request: https://github.com/bitcoin/bitcoin/pull/3875
- reference pull request: https://github.com/bitcoin/bitcoin/pull/3481
- uptime report: http://bitcoinstats.com/network/dns-servers/ (credit: Christian Decker)

##### 2. 30-day and 90-day chart (2014-03-09 - 2014-03-22) (2 weeks) (done)
- use average hits from daily chart
  - http://getaddr.bitnodes.io/dashboard/chart/?days=30

##### 3. annotate chart (2014-04-04 - 2014-04-06) (3 days) (done)
- show status message on 24-hour chart, e.g. server maintenance or crawler restart

##### 4. advanced stats (2014-04-19 - 2014-05-04) (16 days) (done)
- capture unique inv messages
- calculate block and transaction propagation time
  - http://homepages.gsd.inesc-id.pt/~ler/docencia/rcs1213/papers/P2P2013_041.pdf

##### 5. add master/slave support (2014-05-05 - 2014-05-09) (5 days) (done)
- add support to launch crawl.py and ping.py in master/slave processes

##### 6. crawl.py (2014-05-13) (1 day) (done)
- handle incoming messages and respond to ping
- issue reported in https://github.com/bitcoin/bitcoin/pull/2784#issuecomment-42767220

##### 7. capture inv with tcpdump (2014-05-16 - 2014-05-18) (3 days) (done)
- to improve timestamp accuracy on arrival of an inv message from all reachable nodes
- e.g. sudo tcpdump -i eth0 -w %s.pcap -v -n -G 60 -B 65536
  - rotate TIMESTAMP.pcap every 60 seconds
  - 65MB capture buffer
- cache captured inv messages in redis

##### 8. normalize 24-hour chart (2014-05-24) (1 day) (done)
- to reduce data points for faster chart rendering
- aggregate (mean) 5-minute snapshots into a single 30-minute data point

##### 9. transactions and blocks propagation chart (2014-05-25) (1 day) (done)
- sample announcements from all reachable nodes for each tx/block inv
- show 25/50/75-percentile count of nodes receiving a single inv
- https://getaddr.bitnodes.io/dashboard/#transactions-and-blocks-propagation

#### [Q3] June 1, 2014 - August 31, 2014

##### 1. block height chart (2014-08-02) (1 day) (done)
- show distribution of block heights across the network
- https://getaddr.bitnodes.io/dashboard/#block-heights

##### 2. snapshot navigation (2014-08-03 - 2014-08-04) (2 days) (done)
- add previous/next snapshot navigation
- move nodes summary (currently shown in latest snapshot section) into nodes listing page

##### 3. 60-day chart aggregation (2014-08-05 - 2014-08-07) (3 days) (done)
- aggregate from 24-hour charts instead of parsing actual snapshots

##### 4. node status and alert activation (2014-08-11 - 2014-08-14) (4 days) (done)
- send alert to associated emails when node becomes unreachable

##### 5. network map (2014-08-15 - 2014-08-28) (14 days) (done)
- visualize nodes distribution by ASN
- https://getaddr.bitnodes.io/nodes/network-map/

#### [Q4] September 1, 2014 - November 30, 2014

##### 1. filter unknown value for country/org/asn (2014-09-04) (1 day) (done)
- https://getaddr.bitnodes.io/nodes/?q=unknown-org

##### 2. archival (2014-09-05) (1 day) (done)
- daily export of raw snapshots from export directory to external storage, http://www.tarsnap.com/
- 2MB per snapshot x 288 snapshots per day = 576MB per day = 205GB per year uncompressed
- 3 years retention

##### 3. node status (2014-09-05) (1 day) (done)
- activate tracking of sync status if node is behind the consensus block

##### 4. add latency information (2014-09-08 - 2014-09-09) (2 days) (done)
- latency (in ms) is calculated based on 3 best RTT (pong - ping) for a reachable node in the past 3 hours

##### 5. handle tcp streams in pcap.py (2014-09-09 - 2014-09-11) (3 days) (done)
- extract messages from TCP streams instead of individual packets to include messages from out-of-order packets
- to recover previously missing pongs from [btcd](https://getaddr.bitnodes.io/nodes/?q=btcwire)

##### 6. api endpoints for snapshots, nodes and node status (2014-09-16 - 2014-10-03) (18 days) (done)
- https://getaddr.bitnodes.io/api/#bitnodes-api-v1.0

##### 7. 60-day chart (2014-10-11 - 2014-10-11) (1 day) (done)
- add transactions and blocks propagation chart

##### 8. signed zone file (2014-10-13 - 2014-10-13) (1 day) (done)
- switch from NSD to Knot DNS (https://www.knot-dns.cz/)
- enable automatic DNSSEC signing for bitnodes.io zone file
- http://dnssec-debugger.verisignlabs.com/bitnodes.io
- http://dnsviz.net/d/bitnodes.io/dnssec/

##### 9. dashboard charts (2014-10-14 - 2014-10-15) (2 days) (done)
- switch to C3.js

##### 10. tor node (2014-10-18 - 2014-10-20) (3 days) (done)
- check node with .onion address (https://getaddr.bitnodes.io/#join-the-network)

##### 11. network availability (2014-11-06 - 2014-11-06) (1 day) (done)
- add new chart series to track available nodes, i.e. reachable nodes from crawl.py
- https://getaddr.bitnodes.io/dashboard/#network-availability

##### 12. dashboard charts (2014-11-27 - 2014-11-28) (2 days) (done)
- switch to highcharts; C3.js does not work on touch devices

#### [Q1] December 1, 2014 - February 28, 2015

##### 1. 90-day charts (2014-12-04 - 2014-12-04) (1 day) (done)
- replace 60-day charts with 90-day charts
- https://getaddr.bitnodes.io/dashboard/?days=90

##### 2. new transactions (2014-12-05 - 2014-12-16) (12 days) (done)
- list new transactions announced by reachable nodes in real time
- https://getaddr.bitnodes.io/dashboard/transactions/

##### 3. dns seeder (2014-12-21 - 2014-12-21) (1 day) (done)
- do not publish nodes that are listed in http://www.spamhaus.org/drop/

##### 4. publish services in snapshot page (2014-12-31 - 2014-12-31) (1 day) (done)
- https://getaddr.bitnodes.io/nodes/

##### 5. consensus block and addr propagation (2014-01-03 - 2014-01-08) (6 days) (done)
- periodically broadcast inv for consensus block and addr to reachable nodes

##### 6. node status (2015-01-09 - 2015-01-09) (1 day) (done)
- send up/down alert after 3 (instead of 1) consecutive snapshots

##### 7. leaderboard (2015-01-12 - 2015-01-16) (5 days) (done)
- rank reachable nodes by Peer Index (PIX)
- https://getaddr.bitnodes.io/nodes/leaderboard/

##### 8. node status (2015-01-27 - 2015-01-27) (1 day) (done)
- activate tracking of stalled node, i.e. node that does not appear to be downloading newer blocks from its peers
- related issues: https://github.com/bitcoin/bitcoin/issues/5660, https://github.com/bitcoin/bitcoin/issues/5588, https://github.com/bitcoin/bitcoin/issues/4125

##### 9. api endpoints (2015-02-02, 2015-02-06) (2 days) (done)
- https://getaddr.bitnodes.io/api/#node-latency
- https://getaddr.bitnodes.io/api/#node-bitcoin-address
- https://getaddr.bitnodes.io/api/#leaderboard

##### 10. bitnodes incentive program (2015-02-07 - 2015-02-12) (6 days) (done)
- https://getaddr.bitnodes.io/nodes/incentive/

#### [Q2] March 1, 2015 - May 31, 2015

##### 1. crawl set (2015-03-11 - 2015-03-11) (1 day) (done)
- include reachable nodes checked from https://getaddr.bitnodes.io/#join-the-network in crawl set
- useful for nodes such as https://github.com/ayeowch/bitnodes/issues/13 and https://github.com/bitcoin/bitcoin/issues/5150

##### 2. bitnodes hardware (2015-03-23 - 2015-04-30) (39 days) (done)
- administration interface and public status page
- https://github.com/ayeowch/hardware

##### 3. bitnodes forum (2015-05-04 - 2015-05-08) (5 days) (done)
- for discussions related to the bitnodes project
- https://forum.bitnodes.io

##### 4. bitnodes hardware (2015-05-09 - 2015-05-27) (19 days) (done)
- project repository moved to https://github.com/ayeowch/bitnodes-hardware
- release prep and configuration
- https://getaddr.bitnodes.io/hardware/

#### [Q3] June 1, 2015 - August 31, 2015

##### 1. 1-year charts (2015-06-07 - 2015-06-08) (2 days) (done)
- https://github.com/ayeowch/bitnodes/issues/14

##### 2. storage upgrade (2 days) (done)
- added 2TB SATA 6Gb/s HDD Enterprise for data retention

##### 3. crawl .onion nodes (2015-08-21 - 2015-08-25) (6 days) (done)
- crawl .onion nodes starting from seeds in https://github.com/bitcoin/bitcoin/blob/master/contrib/seeds/nodes_main.txt

##### 4. crawl .onion nodes (2015-08-26 - 2015-08-26) (1 day) (done)
- isolated reachable nodes checked from https://getaddr.bitnodes.io/#join-the-network are no longer included in crawl set to prevent trivial spoofed nodes (credit: Andy Chase)

##### 5. bitnodes hardware (2015-08-21 - 2015-08-31) (11 days) (done)
- upgraded to use odroid-c1+

#### [Q4] September 1, 2015 - November 30, 2015

##### 1. bitnodes is now part of 21.co (2015-10-03 - 2015-10-04) (2 days) (done)
- permanent redirect getaddr.bitnodes.io to bitnodes.21.co

#### Open Tasks

##### bitnodes incentive program
- show list of eligible and verified nodes
- use a provable random node selection instead of Python random()
- add interface in node status page to submit Bitcoin address
- accept public donations, see Lighthouse
- accept additional URLs, see https://tools.ietf.org/html/rfc5785

##### world map
- fit world map within the visible div
- alternatively add an action button to transform div to take up the viewport

##### opt-out
- add opt-out api call to allow node to send POST request to exclude its ip address from being crawled
- show number of excluded nodes
- extends hardcoded list in https://github.com/ayeowch/bitnodes/blob/master/crawl.conf.default#L55

##### subscription
- weekly email report
- network alert, e.g. reachable nodes drops below a set threshold

##### node status
- 90-day uptime report/percentage

##### bitnodes guide
- compile a how-to for getaddr.bitnodes.io

##### sybil attack detection
- see similar report at https://lists.torproject.org/pipermail/tor-consensus-health/2014-January/004134.html

##### all-time charts
- consolidate from 90-day charts

##### add ASN chart
- show leading networks

##### include clients using protocol version < 70001
- 0.7.2, 0.6.3, 0.6.2 (available branches in https://github.com/bitcoin/bitcoin)

##### chart for connection errors from crawl.connect()
- numbers can be used to represent upper bound size of the network, i.e. including all offline nodes

##### node degree
- see http://arxiv.org/abs/1405.7418 (section 9.2)
- compile graph data, e.g. http://snap.stanford.edu/data/p2p-Gnutella08.html

##### network health index
- see http://www.google.com/patents/US8645102
- https://atlas.ripe.net/results/maps/

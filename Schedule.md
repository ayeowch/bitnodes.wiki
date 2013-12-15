# 2013/14
- [Q1] Dec 1, 2013 - Feb 28, 2014
- [Q2] Mar 1, 2014 - May 31, 2014
- [Q3] Jun 1, 2014 - Aug 31, 2014
- [Q4] Sep 1, 2014 - Nov 30, 2014

# 2014/15
- [Q1] Dec 1, 2014 - Feb 28, 2015
- [Q2] Mar 1, 2015 - May 31, 2015
- [Q3] Jun 1, 2015 - Aug 31, 2015
- [Q4] Sep 1, 2015 - Nov 30, 2015

# Scheduled Tasks

## 1. khepri.py (2013-11-24 - 2013-12-07) (2 weeks) (completed)
- second generation Bitcoin network crawler
- switch to greenlets
- switch to redis store; hosted on frontend server
- connect to nodes concurrently checking verack response

## 2. host (2013-12-08 - 2013-12-21) (2 weeks)
- stage 1 provisioning of crawler/seeder
   - US
   - NL
   - SG

## 3. ipv6 (2013-12-15) (1 day) (completed)
- add ipv6 support for khepri.py (update protocol.py)

## 4. chart
- live graph of nodes count vs. time; timestamp <= 24h
  - tornadoweb
- country growth chart
- treemap of ASN > network prefixes
  - e.g. http://internetcensus2012.bitbucket.org/images/hilbert_icmp_map_lowquality.jpg

## 5. map
- show concentration at city level on the world map
- http://cartodb.github.io/tweets_mtvhottest/
- http://tweetping.net/

## 6. host
- stage 2 provisioning of crawler/seeder
   - US
   - NL
   - SG

## 7. survey
- protocol agnostic survey using masscan on port 8333 0.0.0.0/0

## 8. stats
- isTorExitNode()
  - http://exitlist.torproject.org/exit-addresses
  - http://torstatus.blutmagie.de/ip_list_exit.php/Tor_ip_list_EXIT.csv
- graph metrics
  - nodes
  - possible_edges
  - avg_possible_edges
  - edges
  - avg_edges
  - density = edges / possible_edges
  - diameter = 0.35 + 2.06log(nodes), should be close to reached depth
- propagation time
  - block
  - transaction
  - http://homepages.gsd.inesc-id.pt/~ler/docencia/rcs1213/papers/P2P2013_041.pdf

# Misc. Tasks

## 1. group nodes by status
- online, unreachable, timed out, etc.

## 2. claim-a-node
- incentive for running open node
- option for top N nodes to register donation address

## 3. visualize
- http://d3js.org/
- http://egweb.bcgsc.ca/

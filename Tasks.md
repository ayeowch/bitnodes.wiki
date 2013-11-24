# Scheduled Tasks

## 1. bitnodes.py
- switch to greenlets
- switch to redis store; hosted on frontend server
- connect to nodes concurrently checking verack response

## 2. host
- stage 1 provisioning of crawler/seeder
   - US
   - NL
   - SG

## 3. chart
- live graph of nodes count vs. time; timestamp <= 24h
  - tornadoweb
- country growth chart
- treemap of ASN > network prefixes
  - e.g. http://internetcensus2012.bitbucket.org/images/hilbert_icmp_map_lowquality.jpg

## 4. map
- show concentration at city level on the world map

## 5. host
- stage 2 provisioning of crawler/seeder
   - US
   - NL
   - SG

## 6. survey
- protocol agnostic survey using masscan on port 8333 0.0.0.0/0

## 7. stats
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

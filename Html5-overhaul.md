# HTML5 Overhaul 

## Current Report Design 

As of version 2.2, pgBadger reports are not structured. The information is displayed inline. 

The reports contain a list of "items". An item can be a table, a graph or both.

We have currently 16 item :

  * Overall statistics 
  * Hourly statistics 
  * Queries by type 
  * Slowest queries 
  * Queries that took up the most time
  * Most frequent queries 
  * Normalized Slowest queries
  * Locks by type 
  * Sessions per database 
  * Sessions per user 
  * Sessions per host 
  * Connections per database 
  * Connections per user 
  * Connections per host
  * Most frequent events
  * Logs per type


## New Design 

### Sections

We need to dispatch the blocks in several sections. 

* Overall 
  * Overall statistics 
  * Hourly statistics 
* Connections 
  * Connections per database 
  * Connections per user 
  * Connections per host
* Sessions
  * Sessions per database 
  * Sessions per user 
  * Sessions per host 
* Queries 
  * Slowest queries 
  * Queries that took up the most time
  * Most frequent queries 
  * Normalized Slowest queries
* Events
  * Most frequent errors/events
  * Logs per type
* Checkpoints
* Temp Files

### Key Value

For each item a key value must be emphasized. 

### Tables 


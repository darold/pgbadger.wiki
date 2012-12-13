# HTML5 Overhaul 

## Current Report Design 

Check out a sample report here : http://nawak.taadeem.net/out.html

As of version 2.2, pgBadger reports are not structured. The information is displayed inline. 

The reports contain a list of "items". An item can be a list, a table, a graph or both.

We have currently 24 items :

- General info (list)
- Overall statistics (list)
- Hourly statistics (table)
- Queries by seconds (graph)
- Connections by seconds (graph)
- All queries (graph)
- SELECT queries  (graph)
- Write queries (graph)
- Checkpoints (table)
- Checkpoints write buffers (graph)
- Checkpoints wal files usage (graph)
- Queries by type (table + graph)
- Sessions per database  (table + graph)
- Sessions per user  (table + graph) 
- Sessions per host  (table + graph) 
- Connections per database  (table + graph) 
- Connections per user  (table + graph) 
- Connections per host  (table + graph)
- Slowest Queries (table) 
- Queries that took up the most time / Normalized  (table) 
- Most frequent queries / Normalized (table)  
- Slowest queries / Normalized  (table) 
- Most frequent events  (table) 
- Logs per type (table + graph)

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

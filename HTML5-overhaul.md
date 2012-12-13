# HTML5 Overhaul 

## Current Report Design 

Check out a sample report here : http://nawak.taadeem.net/out.html

As of version 2.2, pgBadger reports are not structured. The information is displayed inline. 

The reports contain a list of "items". An item can be a list, a table, a graph or both.

We have currently 24 items :

1. _About_ (list)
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

We need to dispatch the blocks in 7 sections. 

A. Overall 
  * 01 _About_ (list)
  * 02 Overall statistics 
  * 03 Hourly statistics 

B. Connections 
  * Connections per database 
  * Connections per user 
  * Connections per host
C. Sessions
  * Sessions per database 
  * Sessions per user 
  * Sessions per host 
D. Queries 
  * Slowest queries 
  * Queries that took up the most time
  * Most frequent queries 
  * Normalized Slowest queries
E. Events
  * Most frequent errors/events
  * Logs per type
F. Checkpoints
G. Temp Files

### Key Values

For each item key values must be emphasized. This is a number that aggregates information from an item. For exemple : a percentage, a max value or an average.

There may be several key values for one item : the most important is call "First Key Value", the next one is called "Second Key Value", etc.

### Tables 

Tables contain too many information. They should be fully displayed only if the readers **ask** for it. 

For example, we could display only the first 10 lines of a table and let readers _expand_ the table if needed.

### Items

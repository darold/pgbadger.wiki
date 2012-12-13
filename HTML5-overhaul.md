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

We need to dispatch the blocks in 6 sections. 

A. Overall 
  * 01 _About_ (list)
  * 02 Overall statistics 
  * 03 Hourly statistics 

B. Connections 
  * 05 Connections per second 
  * 16 Connections per database 
  * 17 Connections per user 
  * 18 Connections per host

C. Sessions
  * 13 Sessions per database 
  * 14 Sessions per user 
  * 15 Sessions per host 

D. Queries 
  * 06 All Queries
  * 04 Queries per second
  * 07 SELECT Queries
  * 08 Write Queries
  * 12 Queries by type
  * 19 Slowest queries 
  * 20 Queries that took up the most time
  * 21 Most frequent queries 
  * 22 Normalized Slowest queries

E. Events
  * 23 Most frequent errors/events
  * 24 Logs per type

F. Checkpoints
  * 10 Checkpoints write buffers (graph)
  * 11 Checkpoints wal files usage (graph)
  * 09 Checkpoints (tables)

(G. Temp Files ?)

### Key Values

For each item key values must be emphasized. This is a number that aggregates information from an item. For exemple : a percentage, a max value or an average.

There may be several key values for one item : the most important is call "First Key Value", the next one is called "Second Key Value", etc.

### Tables 

Tables contain too many information. They should be fully displayed only if the readers **ask** for it. 

For example, we could display only the first 10 lines of a table and let readers _expand_ the table if needed.

### Items
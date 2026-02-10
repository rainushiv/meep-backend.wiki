# Meep
Meep is a social media platform I built end to end to explore designing backend systems that remains reliable and efficient as usage grows.

## Problem Statement

I chose a social media platform because of the different backend systems like media upload pipelines for fast reads and real time features for low latency chatting. Having already made a CRUD app I decided to build something with real world constraints to understand decisions and trade offs handled in designing real production systems. The system's focus was to have sustained performance and reliability as the usage grew. 

## High Level Architecture 
<p align="center">
<img width="780" height="400" alt="Screenshot 2026-02-09 at 9 53 47 PM" src="https://github.com/user-attachments/assets/7359337f-6679-417d-925e-1d6bcf0a4a46" />
</p>

>High-level architecture highlighting core application services and externally managed workloads.

**Requests:** Client -> API Server -> Services(e.g Media, Search, etc.)



## Engineering Decisions
### Backend Framework Choice
Meep's backend is built on a Bun and Hono framework primarily for its faster startup time when compared to Node.js and Deno. Secondly, working with external packages made me turn away from Deno with its significantly smaller package ecosystem and look towards Bun with its wide support of npm packages and faster package installation. Lastly, Bun's native websockets, JWT and testing support really reduced integration overhead. Enjoying all these benefits came at the cost of harder debugging and integration due to the smaller community and less in depth docs compared to Node.js.



### Elasticsearch
Initially the search layer was done using a SQL query, but with a growing dataset it quickly showed signs of slowing down on a simple username search and with plans to grow and incorporate user posts in the future I needed an alternative. Through research I found Elasticsearch, it's use of parallelization and sharding provided a long term solution to my problem. Integrating Elasticsearch provided quick and sustained search times as my dataset grew and opened the door to vector search on user posts in the future.

### Media Pipeline
Meep's media files were already stored in S3 which accounted for scalability, but media calls to S3 have origin fetch latencies and high bandwidth costs. To optimize for repeated low latency calls I implemented CloudFront. It cached results from high bandwidth workloads removing unnecessary repeated work. The integration offloaded media delivery from the core compute ensuring that the bottleneck would be logic not high bandwidth calls on the core services.

## Trade Offs and Lessons Learned
### Trade Offs
When choosing Bun as my framework instead of Node.js I gained fast start up times, quick package installation and reduced integration overhead. With Bun being a brand new framework I had to accept that I would be spend more time debugging. Elasticsearch provided amazing benefits to my search making it fast, efficient and robust but added a layer of complexity. Elasticsearch required data to be sent directly to it so that the data can be properly processed instead of working through my own database. This lead to the an added layer of data handling, data duplication and the coupling of database and Elasticsearch requests .


 Elasticsearch provided consistent search times as load grew and supported vector search for future expansions. 











These focuses were applied on the search,real time layer and media delivery, but will soon come to the database, client and api server.

# Meep
Meep is a social media platform I built end to end to explore designing backend systems that remains reliable and efficient as usage grows.

## Problem Statement

I chose a social media platform because of the different backend systems like media upload pipelines for fast reads and real time features for low latency chatting. Having already made a CRUD app I decided to build something around real world constraints to understand decisions and trade offs handled for designing real production systems. The system's focus was to have sustained performance and reliability as the usage grew. 

## High Level Architecture 

* Client
* Authentication & Authorization
* API Server
* Database
* Search Layer
* Media Storage and Delivery
* Real-Time Layer

**Request:** Client -> Authentication/Authorization -> API Server -> Service(eg. Search, Media, etc.)

## Engineering Decisions
### Backend Framework Choice
Meep's backend is built on a Bun and Hono framework primarily for its faster startup time when compared to Node.js and Deno. Secondly, working with external packages made me turn away from Deno with its significantly smaller package ecosystem and look towards Bun with its wide support of npm packages and faster package installation. Lastly, Bun's native websockets, JWT and testing support really reduced integration overhead. Enjoying all these benefits meant sacrificing community support and in depth docs that came with Node.js making debugging and integration difficult at times.

### Elasticsearch
Initially the search was done through a regular SQL query but after running tests g with external packages made me turn away from Deno with its significantly smaller package ecosystem and look towards Bun with its wide support of npm packages and faster package installation. Lastly, Bun's native websockets, JWT and testing support really reduced integration overhead. Enjoying all these benefits meant sacrificing community support and in depth docs that came with Node.js making debugging and integration difficult at times.












These focuses were applied on the search,real time layer and media delivery, but will soon come to the database, client and api server.

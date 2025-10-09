```mermaid
---
title: CORS
---
stateDiagram-v2
    site1: my-site.com in browser
    site2: colabprod01.pace.edu
    site1 --> site2: makes a request to
    site3: browser allows response
    site4: browser rejects response
    site2--> site3: allow cross-site requests
    site2--> site4: no cross-site requests



```
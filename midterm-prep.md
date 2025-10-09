```mermaid
---
title: Simple sample
---
stateDiagram-v2
    site1: my-site.com
    site2: colabprod01.pace.edu
    site1 --> site2: makes a request to
    site3: my-site.com allows response
    site4: my-site.com rejects response
    site2--> site3: says to allow cross-site requests
    site2--> site4: says to not allow cross-site requests



```
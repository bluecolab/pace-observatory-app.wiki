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


```mermaid
gantt
    title A Gantt Diagram
    dateFormat YYYY-MM-DD
    section AWM-64 - Shift focus to greater Pace Community
        Remove Wildlife Page    :a1, 2025-09-15, 2025-09-26
```
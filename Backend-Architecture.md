```
Work in Progress
```

* Author: Andy Rash

A document explaining the logical and infrastructural components of the backend service, and their relationships and dependencies. Additionally, a separate component may be dedicated to the consideration and selection of a technology stack. We have preliminarily discussed Swift using a server-oriented platform like Perfect or Vapor.

# Introduction
# Functional Requirements
    ## What does the backend offer
    ## Infrastructure
        ### DigitalOcean
            #### different servers for production and development
        ### Testing with Travis
            #### test driven development
    ## Technology Stack
        ### Docker
        ### Web Proxy
        ### Supervisor (maintains Vapor app)
        ### Vapor (Swift web framework)
        ### Fluent ORM and PostgreSQL (RDBMS)
# Application Programming Interface (API)
    ## General Purpose Endpoints
    ## User System
        ### Authentication Infrastructure
        ### Authorization Infrastructure
            #### Sessions vs. Tokens
        ### Users Necessitate a Database

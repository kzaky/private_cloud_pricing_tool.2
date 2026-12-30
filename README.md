# Private cloud pricing tool

![framework: Rails 4.2](https://img.shields.io/badge/framework-Rails_4.2-cc0000) ![language: Ruby](https://img.shields.io/badge/language-Ruby-701516) ![year: 2014](https://img.shields.io/badge/year-2014-0284c7) ![state: data model only](https://img.shields.io/badge/state-data_model_only-4b5563) ![status: archived](https://img.shields.io/badge/status-archived-9ca3af)

> This repository is archived. It is kept as a record of older work and is not maintained.

The start of a tool for pricing a private cloud for a customer, in Ruby on Rails 4.2. The migrations are dated December 2014. It got as far as the data model: there are ten models and their migrations, one navbar partial, and no routes or screens.

## The data model

```mermaid
erDiagram
    CUSTOMER ||--o{ VIRTUAL_MACHINE : has
    CUSTOMER ||--o| CX_SERVER : has
    CUSTOMER ||--o| CX_SWITCH : has
    CUSTOMER ||--o| CX_STORAGE : "belongs to"
    VIRTUAL_MACHINE ||--o| OPERATING_SYSTEM : runs
    VIRTUAL_MACHINE ||--o{ SOFTWARE_APP : runs
    SERVER
    STORAGE
    SWITCH
```

`Server`, `Storage` and `Switch` are stand-alone catalogue tables. The `Cx` models hold a customer's own choice of server, switch and storage.

## State

| Part | Status |
|---|---|
| Models and migrations | 10 of each |
| Routes | None defined |
| Controllers | Only `ApplicationController` |
| Views | A layout and a navbar partial |

## Run it

It needs Ruby and Rails 4.2.11, which are both long out of support. I have not run it recently.

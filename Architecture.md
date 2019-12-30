## Overview
The design principal of ByteWedge is:
* simple and easy to reason about
* stateless
* secure
* highly available
* horizontal scalable
* easy to operate and update

## Diagram
```
                                                        ┌─────────────ByteWedge Kubernetes Namespace────────────────┐
┌───Customer Data Center────────┐                       │                                                           │
│                               │                       │                     ┌──────cockroachdb───────────┐        │
│                 ┌───────────┐ │                       │                ┌───▶│      BLOB Store            │        │
│  ┌──────┐       . Wedge A   │ │                       │    ┌────────┐  │    └───────────────┬────────────┘        │
│  │json A│──────▶ )          │ │            wss://mqtt .    │Injector├──┤                    │                     │
│  └──────┘       '     tags  │─┼─────────┬───────────▶( )──▶│ ┌──────┴─┐│     .───.    ┌──────────┐                │
│                 │     ...   │ │         │             '    └─┤Injector││    (     )   │ Qu┌──────┴───┐            │
│                 └───────────┘ │         │           data     │  ...   ││    │`───'│   │ Ex│ Q┌───────┴──┐         │
│                 ┌───────────┐ │         │             │      └────────┘└───▶│DB/HA│   └───┤ E│ Qu┌──────┴───┐     │
│  ┌──────┐       . Wedge B   │ │         │             │                     └──┬──┘       └──┤ Ex│ Query    │     │
│  │json B│─────▶( )          │ │         │             │                        │             └───┤ Executor │     │
│  └──────┘       '     tags  │─┼─────────┘             │         ┌──────────────┘  ┌─────────┐    └──────────┘     │
│                 │     ...   │ │                       │         │                 │query pod│          ▲          │
│                 └───────────┘ │                       │         │      add/delete─│ informer│          │          │
│                               │                       │      ┌─────┐       │      └─────────┘          │          │
│                               │                       │      │ ┌───┴─◀─────┘                           │          │
└───────────────────────────────┘                       │      └─┤ API │────────dns load balance─────────┘          │
                                                        │        └─▲───┘                                            │
                                                        └────────query──────────────────────────────────────────────┘
                                                                   '                                                 
                                                              https://graphql                                        
```
### What if your web3 provider fails

```mermaid
flowchart LR

A[Main provider] -->B(Backup provider)
```

The idea is to switch to backup provider if main provider is failing.

TODO: 
create clever way of switching to backup provider (based on number of failures etc.) After some time try to switch back.
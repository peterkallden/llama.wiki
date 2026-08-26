# Configuration and Capabilities

The effective tool view is resolved by the host:

```text
registered tools
      |
host-allowed capabilities
      |
configured profile and policy
      |
effective tool view
      |
compact model projection
```

`registered` does not mean `available`, `available` does not mean `enabled`,
and `enabled` does not mean `authorized`. Client requests cannot select or
widen the authority of a running daemon. Profile and capability changes that
affect the exposed view are restart-required so one instance keeps an
immutable, inspectable snapshot.

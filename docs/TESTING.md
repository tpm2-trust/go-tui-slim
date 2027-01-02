# Testing

How the module is tested.

## Tests

```
GOWORK=off go test -count=1 ./...
```

The lock of the whole process is tested where it can be taken: as root, or
with an unlimited `RLIMIT_MEMLOCK`; elsewhere that test says why it skips.

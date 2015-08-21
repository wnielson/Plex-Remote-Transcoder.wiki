# Improvements & Additional Features

## Load Balancing

Currently, there is no load balancing.  You can add more than one transcode `slave`, but only one of them is used.  Possible load balancing options include:

### Round-robin

As transcode requests come in, we simply pick the next `slave` from the list.  This method is trivial to implement but not necessarily the most efficient.  Consider that not all transcode requests are the same--some are direct copy (change of container), which are relatively cheap, whereas some requests involve re-encoding, which is expensive.

### Fill-up

If each host has a maximum number of "transcode slots" available, we can send transcode jobs to the same `slave` until it has been fully saturated with work before moving on to the next host.  This actually suffers from similar limitations as the round-robin approach.

### Real-Time Load-Based Balancing

Before deciding which host to delegate a transcode request to, we first check the current (and historical) load for `slave` and pick the one with the lowest load.  This should lead to better utilization of each transcode `slave`.

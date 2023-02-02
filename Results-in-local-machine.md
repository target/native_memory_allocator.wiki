Results in local using JDK 17. Running on a 2018 MacBook Pro, 6 core Intel i7, 32GB RAM.

In the OffHeapGetPutBenchmark test NMA and RocksDB are populated with 50,000 byte array values of size 100KB each (5GB of data)

The keys are the strings "0" - "49999"

In NMA tests data is not persisted on disk.

```
 ./gradlew clean jmh
```


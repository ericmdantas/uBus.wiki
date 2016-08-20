```shell
# npm run bench

on                      x 379,606 ops/sec ±1.26% (87 runs sampled)
once                    x 221,307 ops/sec ±4.37% (70 runs sampled)
off - single            x 307,957 ops/sec ±12.99% (86 runs sampled)
off - array             x 354,512 ops/sec ±2.23% (88 runs sampled)
emit - on               x 366,413 ops/sec ±1.37% (88 runs sampled)
emit - on - params      x 357,461 ops/sec ±1.81% (88 runs sampled)
emit - once             x 324,629 ops/sec ±7.30% (86 runs sampled)
emit - once - params    x 370,222 ops/sec ±1.59% (90 runs sampled)
```
## Legend

Unit | Notation | Magnitude
------------ | :-------------: | -------------:
Nanosecond | `1 ns` | <code>1 x 10<sup>-9</sup> seconds</code>
Microsecond | `1 us` | <code>1 x 10<sup>-6</sup> seconds</code>
Millisecond | `1 ms` | <code>1 x 10<sup>-3</sup> seconds</code>
Second | `1 s` | `1 second`

## Latencies

### First-Order of Magnitude

Example | Duration | Description
------------ | -------------: | -------------
L1 cache reference | `1 ns`
Branch mispredict | `3 ns`
L2 cache reference | `4 ns`
Mutex lock / unlock | `17 ns`
Main memory reference | `100 ns`

### Second-Order of Magnitude

Example | Duration | Description
------------ | -------------: | -------------
Compress 1KB with Zippy | `2 us`
Read 1 MB sequentially from memory | `6 us`
Send 1K bytes over 1 Gbps network? | `10 us`
SSD: Read randomly | `16 us`
SSD: Read 1 MB sequentially | `98 us`
Round trip in same datacenter | `500 us`

### Third-Order of Magnitude

Example | Duration | Description
------------ | -------------: | -------------
HDD: Disk seek | `3 ms`
HDD: Read 1 MB sequentially | `1 ms`
Packet: Roundtrip - CA / Netherlands | `150 ms`

## References
* [Latency Numbers Every Programmer Should Know By Year](https://people.eecs.berkeley.edu/~rcs/research/interactive_latency.html)
* [Brendan Gregg: "Systems Performance: Enterprise and the Cloud"](https://www.safaribooksonline.com/library/view/systems-performance-enterprise/9780133390124/)

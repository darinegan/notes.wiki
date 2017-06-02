## Legend

Unit | Notation | Magnitude
------------ | :-------------: | -------------:
Nanosecond | `1 ns` | <code>1 x 10<sup>-9</sup> seconds</code>
Microsecond | `1 us` | <code>1 x 10<sup>-6</sup> seconds</code>
Millisecond | `1 ms` | <code>1 x 10<sup>-3</sup> seconds</code>
Second | `1 s` | `1 second`

## Latencies

Order | Example | Duration | Scaled
:------------: | ------------ | :-------------: | ------------:
1<sup>st</sup> | 1 CPU cycle (register access) @ 3.3GHz | `0.3 ns` | 1 second
1<sup>st</sup> | L1 cache reference | `0.9 ns` | 3 seconds
1<sup>st</sup> | L2 cache reference | `2.8 ns` | 9 seconds
1<sup>st</sup> | L3 cache reference | `12.9 ns` | 43 seconds
1<sup>st</sup> | Mutex lock / unlock | `17 ns` | 56 seconds
1<sup>st</sup> | Main memory access (DRAM, from CPU) | `120 ns` | 6 minutes
2<sup>nd</sup> | Send 1K bytes over 1 Gbps network | `8 us` | 7 hours
2<sup>nd</sup> | SSD: I/O (flash memory) | `50-150 us` | 2-6 days
3<sup>rd</sup> | HDD: I/O | `1-10 ms` | 1-12 months
3<sup>rd</sup> | Internet: SF / NY | `40 ms` | 4 years
3<sup>rd</sup> | Internet: SF / UK | `81 ms` | 8 years
3<sup>rd</sup> | Internet: SF / Oz | `183 ms` | 19 years
4<sup>th</sup> | TCP: Packet Retransmit | `1-3 s` | 105-317 years

## References
* [Latency Numbers Every Programmer Should Know By Year](https://people.eecs.berkeley.edu/~rcs/research/interactive_latency.html)
* [Brendan Gregg: "Systems Performance: Enterprise and the Cloud"](https://www.safaribooksonline.com/library/view/systems-performance-enterprise/9780133390124/)

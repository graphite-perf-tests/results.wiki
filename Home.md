# Problems
* There a lot of different backends (and setups) of Graphite. Sometimes it's not clear what are pros and cons of different setups
* Different workloads may requires different components (e.x. mostly-write, mostly-read, mixed)

# What to test
* Graphite-web, graphite-api (including forks) in terms of reading performance - it's unclear what is faster.
* Different graphite storage backends: cassandra (+cyanite), influxdb (+graphite-influxdb), whisper, ceres, booking's setup (carbonzipper)
* Different methods of relays - haproxy + carbon-relay, carbon-c-relay, carbon-relay-ng
* Different load models - mostly writing one (write as much as you can, read just a little, from time to time), mostly reading (read a lot, write just a little), mixed (something like 80/20 and 50/50 writes/reads, like it can be in real world environment)
* Single server and Clustering support. How solution will scale, etc.
* Different types of load - for example paranoid collectd-based setup may use only one TCP connection for sending the data, and that will make haproxy useless.

All python software should be tested with different versions of python, because pypy2 seems to have quite huge advantage over python2 in terms of running carbon-writer and carbon-relay.

Also we should try to identify bottlenecks - like try to graph a lot of stats about graphite servers and graphite stack itself. That may help authors to optimize their solution.

# Methodology
TBD

Some ideas:
* Use my https://github.com/Civil/graphite_perf_test_go to generate graphite's load (it should be modified to use statsd to send stats to graphite, and maybe modified to include some scripts that will produce nice gnuplot-friendly output)
* For graphite-api testing - yandex-tank - also need to investigate how to plot it in a nice way.
* For all the tasks there should be several different tests - linear increasing load until setup breaks and constant load (at least, maybe we should include constant load with peaks)
* All tests should be repeated several times (maybe it's good idea to repeat each step for, let's say, 10 times for start, and get mean value + stddev in gnuplot results).
* Test methodology should be as documented as possible, so everybody will be able to repeat it on their hardware if they want to.

We should decide what to monitor on the graphite server system and with what precision (1s is of course would be very nice, but that can be too heavy). It should be at least basic metrics: CPU, Memory, disk I/O (iops, bytes/s), disk space usage. Also it can be nice to have data for some stuff like detailed memory usage (from /proc/PID/status), context switched (global + by process), IRQs, etc.

# Test environment
TBD

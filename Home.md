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

# Test environment
TBD

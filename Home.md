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

In fact relay shouldn't be a problem for graphite installation, so basic idea is to find one that is fastest, after that we should use only one relay for all other setups (if it's needed by setup itself, e.x. one-server influxdb can work without any relays at all). We should do that before testing backends.

All python software should be tested with different versions of python, because pypy2 seems to have quite huge advantage over python2 in terms of running carbon-writer and carbon-relay. Maybe it's worth to test http://nuitka.net/ (but I think that it's not worth to spend too much time for that). Also maybe it'll be worth to test http://numba.pydata.org/

Also we should try to identify bottlenecks - like try to graph a lot of stats about graphite servers and graphite stack itself. That may help authors to optimize their solution.

# Methodology
***WIP***

One of the main ideas is to try to analyze real-world situations and determine load patter for them and then, to determine how much load will each setup be able to handle.

## List of the situations

1. Performance testing environment
 Load is mostly write-only. At most one client with several not that complex graphs. Idea behind this, that during performance tests we need to collect as much data as possible, but we usually need to overview only few metrics, like CPU load, RAM usage, load.
2. Day to day sysadmin environment.
 Load is mixed read + write. Though read queries are simple but almost constant. It should emulate setup where we have nagios/icinga that do some simple queries for pretty recent data. From time to time there also should be some more or less complex queries for long periods of the data (emulating the load of the sysadmin that looks on some dashboards).
3. Some medium-small company load.
 Load is still mixed read + write. Though there should be something like 10-20RPS to graphite-api on read. Both regular from nagios/icinga and complex with a lot of functions, etc. Idea behind this is to emulate load where you not only need to check the data from time to time, but you also collect some complex stats about applications you run and you need to do some complex queries from time to time, like sumSeries(*.metric200.*) for 200 hosts and 100 metrics, and so on. And developers usually looks for such graphs from time to time.

1-3 should run graphite on a single machine (we are thinking that we are quite limited in resources, and such companies will use some average hardware or virtual machines).

TBD about the larger setups. Something like clustering?

## Some ideas
* Use my https://github.com/Civil/graphite_perf_test_go to generate graphite's load (it should be modified to use statsd to send stats to graphite, and maybe modified to include some scripts that will produce nice gnuplot-friendly output)
* For graphite-api testing - yandex-tank - also need to investigate how to plot it in a nice way.
* For all the tasks there should be several different tests - linear increasing load (read, write, read + write) until setup breaks and constant load (at least, maybe we should include constant load with peaks).
* All tests should be repeated several times (maybe it's good idea to repeat each step for, let's say, 10 times for start, and get mean value + stddev in gnuplot results).
* Test methodology should be as documented as possible, so everybody will be able to repeat it on their hardware if they want to.
* We should have scripts to start load with required parameters/patterns and we also should have some sort of OS image with everything installed so people will be able to reproduce what we've done.

We should decide what to monitor on the graphite server system and with what precision (1s is of course would be very nice, but that can be too heavy). It should be at least basic metrics: CPU, Memory, disk I/O (iops, bytes/s), disk space usage. Also it can be nice to have data for some stuff like detailed memory usage (from /proc/PID/status), context switched (global + by process), IRQs, etc.

# Test environment
For some basic tests and to test some of the setups, I'll use my notebook (i7-4710HQ, 16GB Ram, dedicated crucial m550 512GB (50% overprovisioning), 1GBit Atheros-Quallcomm E220x as a network card) as a graphite server and jetson tk1 (4x Cortex A15, 2.3GHz, 2GB Ram, 1GBit PCIe r8169-based network card). For more complex setups I'll need better HW. "graphite-server" should be more or less equivalent for cheap servers that you can find with different hostings.

TODO: Maybe it's not good idea to use Jetson as a load generator. I've got old notebook, maybe it'll be a bit better for that, but I don't remember whether it have 1 gbit lan or not.

***TBD***
## Getting Started

A couple key assumptions before getting started

1. I'm using a Macbook Pro and VirtualBox
2. These instructions are based on HDP 2.1

### Prepare Sandbox

1. Download and install the [Hortonworks Sandbox] (http://hortonworks.com/products/hortonworks-sandbox/#install)
2. Update Port Forwarding on your Sandbox Network Adapter.  This is done via Virtual Box > Settings.  Add the following ports:
  * 9092 (storm)
  * 8005 (storm)
  * 8983 (solr)
3. Make sure to enable Ambari from here http://127.0.0.1:8000/about/

![](https://github.com/timveil/twitter-dashboard-hdp/wiki/images/enable-ambari.png)

4. Install the Apache Kafka Technical Preview for HDP 2.1.  Follow Steps 1 - 4 from the [Kafka Tutorial](http://hortonworks.com/hadoop-tutorial/simulating-transporting-realtime-events-stream-apache-kafka/)





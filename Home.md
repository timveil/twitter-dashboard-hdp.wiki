
![](https://github.com/timveil/twitter-dashboard-hdp/wiki/images/dashboard.png)

## About

This project monitors the [Twitter Sample Stream](https://dev.twitter.com/docs/api/1.1/get/statuses/sample) using a number of technologies bundled with the Hortonworks Data Platform (HDP).
This publicly available stream of data represents roughly **%1** of all real-time Twitter activity.
The [Twitter Firehose](https://dev.twitter.com/docs/api/1.1/get/statuses/firehose), which includes all activity, is not publicly available.
As a result, this application applies a **multiplier** to incoming events to simulate a significantly faster stream of data.


## Before You Begin

A couple things to consider before getting started

1. I'm using a Mac
1. Among other wonderful tools, I have Java, Maven, Git, VirtualBox and IntelliJ installed on my Mac
1. You'll need a [Twitter Developer Account](https://dev.twitter.com/)

##

## Get the Hortonworks Sandbox

1. Download and install the [Hortonworks Sandbox] (http://hortonworks.com/products/hortonworks-sandbox/#install)
1. Give your Sandbox instance `8192` MB of RAM and `4` CPUs
1. Update your `/etc/hosts` file to point `127.0.0.1` to `sandbox.hortonworks.com`
1. Update Port Forwarding on your Sandbox Network Adapter.  This is done via Virtual Box > Settings.  Add the following ports:
  * `9092` (storm)
  * `8005` (storm)
  * `8983` (solr)
1. Start the Sandbox from VirtualBox instance

## Choose Your Flavor
1. [[Install Instructions for HDP 2.1|Install Instructions for HDP 2.1]]
1. [[Install Instructions for HDP 2.2|Install Instructions for HDP 2.2]]
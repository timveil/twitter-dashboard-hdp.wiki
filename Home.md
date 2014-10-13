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

4. Install Apache Ant

    ```
        yum install ant
    ```

4. Install the Apache Kafka Technical Preview for HDP 2.1.  Follow Steps 1 - 4 from the [Kafka Tutorial](http://hortonworks.com/hadoop-tutorial/simulating-transporting-realtime-events-stream-apache-kafka/)
5. Install Apache Solr.  To simplify this process, I created a `install_solr.sh` file in root's home directory with the following content.  Make sure to run `chmod a+x install_solr.sh` before executing.

    ```
        #!/bin/bash

        # create solr user
        adduser solr
        echo solr | passwd solr --stdin

        # create solr home directory
        mkdir /opt/solr
        chown solr:solr /opt/solr

        su solr <<ENDCOMMANDS
        cd /opt/solr

        # download and install solr
        wget http://archive.apache.org/dist/lucene/solr/4.7.2/solr-4.7.2.zip
        unzip -q solr-4.7.2.zip
        rm -rf solr-*.zip

        # download and install banana
        wget https://github.com/LucidWorks/banana/archive/banana-1.4.tar.gz
        tar -zxf banana-1.4.tar.gz
        rm -rf banana-*.gz

        # prepare solr
        cp -r /opt/solr/solr-4.7.2/example /opt/solr/solr-4.7.2/hdp
        rm -rf /opt/solr/solr-4.7.2/hdp/example* /opt/solr/solr-4.7.2/hdp/multicore
        mv /opt/solr/solr-4.7.2/hdp/solr/collection1 /opt/solr/solr-4.7.2/hdp/solr/tweets
        rm -rf /opt/solr/solr-4.7.2/hdp/solr/tweets/core.properties

        # build banana and copy war
        cd /opt/solr/banana-banana-1.4
        mkdir build
        ant

        cp /opt/solr/banana-banana-1.4/build/banana-0.war /opt/solr/solr-4.7.2/hdp/webapps/banana.war
        cp /opt/solr/banana-banana-1.4/jetty-contexts/banana-context.xml /opt/solr/solr-4.7.2/hdp/contexts/


        ENDCOMMANDS

    ```


6. Make sure that the Storm services are started in Ambari.  They are not started by default.

test http://127.0.0.1:8983/solr
test http://127.0.0.1:8983/banana





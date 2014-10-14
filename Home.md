## Getting Started

A couple things to consider before getting started

1. I'm using a Mac
1. Among other wonderful tools, I have Java, Maven, Git, VirtualBox and IntelliJ installed on my Mac
1. You'll need a [Twitter Developer Account](https://dev.twitter.com/)
1. These instructions are based on HDP 2.1
1. This looks long and complicated but it's really pretty simple

### Prepare Your Mac

1. Download and install the [Hortonworks Sandbox] (http://hortonworks.com/products/hortonworks-sandbox/#install)
1. Give your Sandbox instance 8192 MB of RAM and 4 CPUs
1. Update your `/etc/hosts` file to point `127.0.0.1` to `sandbox.hortonworks.com`
1. Update Port Forwarding on your Sandbox Network Adapter.  This is done via Virtual Box > Settings.  Add the following ports:
  * 9092 (storm)
  * 8005 (storm)
  * 8983 (solr)
1. Start the Sandbox from VirtualBox instance

### Prepare the Hortonworks Sandbox

1. Open [Hue](http://sandbox.hortonworks.com:8000/about/) and enable Ambari

    ![](https://github.com/timveil/twitter-dashboard-hdp/wiki/images/enable-ambari.png)

1. Connect via SSH to the Sandbox

    ```bash
        ssh root@sandbox.hortonworks.com -p 2222
    ```

1. Install the Apache Kafka Technical Preview for HDP 2.1.  Follow Steps 1 - 4 from the [Kafka Tutorial](http://hortonworks.com/hadoop-tutorial/simulating-transporting-realtime-events-stream-apache-kafka/)
  1. Once Kafka has been started create the `tweets` topic

  ```bash
    cd /usr/lib/kafka
    bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic tweets
  ```

1. Install Apache Solr
  1. To simplify this process, I created a `install_solr.sh` file in root's home directory with the following content:

    ```bash
        #!/bin/bash

        # create solr user
        adduser solr
        echo solr | passwd solr --stdin

        # create solr home directory
        mkdir /opt/solr
        chown solr:solr /opt/solr

        # create necessary hdfs directory
        su hdfs <<ENDCOMMANDS
        hadoop fs -mkdir -p /user/solr
        hadoop fs -chown solr /user/solr
        ENDCOMMANDS

        su solr <<ENDCOMMANDS
        cd /opt/solr

        # download and install solr
        wget http://apache.mirrors.hoobly.com/lucene/solr/4.10.1/solr-4.10.1.zip
        unzip -q solr-4.10.1.zip
        rm -rf solr-*.zip

        # download and install banana
        wget https://github.com/LucidWorks/banana/archive/banana-1.4.tar.gz
        tar -zxf banana-1.4.tar.gz
        rm -rf banana-*.gz

        # prepare solr
        cp -r /opt/solr/solr-4.10.1/example /opt/solr/solr-4.10.1/hdp
        rm -rf /opt/solr/solr-4.10.1/hdp/example* /opt/solr/solr-4.10.1/hdp/multicore
        mv /opt/solr/solr-4.10.1/hdp/solr/collection1 /opt/solr/solr-4.10.1/hdp/solr/tweets
        rm -rf /opt/solr/solr-4.10.1/hdp/solr/tweets/core.properties

        # build banana
        cd /opt/solr/banana-banana-1.4
        sed -i 's/localhost/sandbox.hortonworks.com/g' /opt/solr/banana-banana-1.4/src/app/dashboards/default.json
        sed -i 's/collection1/tweets/g' /opt/solr/banana-banana-1.4/src/app/dashboards/default.json
        mkdir build
        yum -y install ant
        ant

        # copy banana war to solr
        cp /opt/solr/banana-banana-1.4/build/banana-0.war /opt/solr/solr-4.10.1/hdp/webapps/banana.war
        cp /opt/solr/banana-banana-1.4/jetty-contexts/banana-context.xml /opt/solr/solr-4.10.1/hdp/contexts/
        ENDCOMMANDS

    ```

    1.  make `install_solr.sh` executable

    ```bash
        chmod a+x install_solr.sh
    ```

    1. run `install_solr.sh`

    ```bash
        ./install_solr.sh
    ```

1. Configure Apache Solr
  1. edit `/opt/solr/solr-4.10.1/hdp/solr/tweets/conf/solrconfig.xml`
  1. replace existing <directoryFactory> definition with the following:

    ```xml
        <directoryFactory name="DirectoryFactory" class="solr.HdfsDirectoryFactory">
            <str name="solr.hdfs.home">hdfs://sandbox.hortonworks.com:8020/user/solr</str>
            <bool name="solr.hdfs.blockcache.enabled">true</bool>
            <int name="solr.hdfs.blockcache.slab.count">1</int>
            <bool name="solr.hdfs.blockcache.direct.memory.allocation">true</bool>
            <int name="solr.hdfs.blockcache.blocksperbank">16384</int>
            <bool name="solr.hdfs.blockcache.read.enabled">true</bool>
            <bool name="solr.hdfs.blockcache.write.enabled">true</bool>
            <bool name="solr.hdfs.nrtcachingdirectory.enable">true</bool>
            <int name="solr.hdfs.nrtcachingdirectory.maxmergesizemb">16</int>
            <int name="solr.hdfs.nrtcachingdirectory.maxcachedmb">192</int>
        </directoryFactory>
    ```

  1. update lockType

    ```xml
        <lockType>hdfs</lockType>
    ```

  1. update openSearcher

    ```xml
        <openSearcher>true</openSearcher>
    ```

  1. for "schema-less" indexing add the following in the `Update Processors` section

    ```xml
        <updateRequestProcessorChain name="add-unknown-fields-to-the-schema">
            <processor class="solr.UUIDUpdateProcessorFactory" />
            <processor class="solr.LogUpdateProcessorFactory"/>
            <processor class="solr.DistributedUpdateProcessorFactory"/>
            <processor class="solr.RemoveBlankFieldUpdateProcessorFactory"/>
            <processor class="solr.ParseBooleanFieldUpdateProcessorFactory"/>
            <processor class="solr.ParseLongFieldUpdateProcessorFactory"/>
            <processor class="solr.ParseDoubleFieldUpdateProcessorFactory"/>
            <processor class="solr.ParseDateFieldUpdateProcessorFactory">
                <arr name="format">
                    <str>yyyy-MM-dd'T'HH:mm:ss.SSSZ</str>
                    <str>yyyy-MM-dd'T'HH:mm:ss,SSSZ</str>
                    <str>yyyy-MM-dd'T'HH:mm:ss.SSS</str>
                    <str>yyyy-MM-dd'T'HH:mm:ss,SSS</str>
                    <str>yyyy-MM-dd'T'HH:mm:ssZ</str>
                    <str>yyyy-MM-dd'T'HH:mm:ss</str>
                    <str>yyyy-MM-dd'T'HH:mmZ</str>
                    <str>yyyy-MM-dd'T'HH:mm</str>
                    <str>yyyy-MM-dd HH:mm:ss.SSSZ</str>
                    <str>yyyy-MM-dd HH:mm:ss,SSSZ</str>
                    <str>yyyy-MM-dd HH:mm:ss.SSS</str>
                    <str>yyyy-MM-dd HH:mm:ss,SSS</str>
                    <str>yyyy-MM-dd HH:mm:ssZ</str>
                    <str>yyyy-MM-dd HH:mm:ss</str>
                    <str>yyyy-MM-dd HH:mmZ</str>
                    <str>yyyy-MM-dd HH:mm</str>
                    <str>yyyy-MM-dd</str>
                </arr>
            </processor>
            <processor class="solr.AddSchemaFieldsUpdateProcessorFactory">
                <str name="defaultFieldType">text_general</str>
                    <lst name="typeMapping">
                        <str name="valueClass">java.lang.Boolean</str>
                        <str name="fieldType">booleans</str>
                    </lst>
                    <lst name="typeMapping">
                        <str name="valueClass">java.util.Date</str>
                        <str name="fieldType">tdates</str>
                    </lst>
                    <lst name="typeMapping">
                        <str name="valueClass">java.lang.Long</str>
                        <str name="valueClass">java.lang.Integer</str>
                        <str name="fieldType">tlongs</str>
                    </lst>
                    <lst name="typeMapping">
                        <str name="valueClass">java.lang.Number</str>
                        <str name="fieldType">tdoubles</str>
                    </lst>
            </processor>
            <processor class="solr.RunUpdateProcessorFactory"/>
        </updateRequestProcessorChain>

    ```

  1.  update the `/update` request handler to match below

    ```xml
        <requestHandler name="/update" class="solr.UpdateRequestHandler">
            <lst name="defaults">
                <str name="update.chain">add-unknown-fields-to-the-schema</str>
            </lst>
        </requestHandler>
    ```

1. Start Apache Solr

    ```bash
        cd /opt/solr/solr-4.10.1/hdp
        java -jar start.jar
    ```

  1. Make sure you can hit both [Solr](http://sandbox.hortonworks.com:8983/solr) and [Banana](http://sandbox.hortonworks.com:8983/banana).  Its ok for the Banana default dashboard to throw errors at this point.
  1. Add the `tweets` core to Solr. `instanceDir` is `/opt/solr/solr-4.10.1/hdp/solr/tweets`

    ![](https://github.com/timveil/twitter-dashboard-hdp/wiki/images/tweets-core.png)

1. Delete jars from Storm lib folder that will cause conflicts during our topology deployment

    ```bash
        rm -rf /usr/lib/storm/lib/httpclient-4.1.1.jar
        rm -rf /usr/lib/storm/lib/httpcore-4.1.jar
    ```

1. Start all Storm services from Ambari.  They are not started by default.


### Build and Deploy the Storm Topology

1. Clone the GitHub project to your local machine

    ```bash
        git clone https://github.com/timveil/twitter-dashboard-hdp.git
    ```

1. Package the Storm topology

    ```bash
        # cd into the root of the newly cloned project
        cd twitter-dashboard-hdp

        # execute maven package command
        mvn package

        # cd into the storm/target directory
        cd storm/target
    ```

1. Upload the topology to the Sandbox

    ```bash
        scp -P 2222 storm-1.0-SNAPSHOT.jar root@sandbox.hortonworks.com:

    ```

1. SSH into the Sandbox

    ```bash
        ssh root@sandbox.hortonworks.com -p 2222
    ```

1. Deploy the freshly uploaded topology

    ```bash
        storm jar storm-1.0-SNAPSHOT.jar dashboard.storm.Harness
    ```
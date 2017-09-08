Prerequisites
=============

* Maven (https://maven.apache.org/guides/getting-started/).
* An __Evaluation License__ for the X Platform [http://license.neeveresearch.com](http://license.neeveresearch.com)

Building
========

The easiest way to get started is to clone the project and build it.

1.  Clone the project:

    ```sh
    git clone https://github.com/neeveresearch/nvx-app-hornet-tick-to-trade.git
    ```

2.  To build and run this application you will require an evaluation license for the X Platform. You can obtain a license by visiting [http://license.neeveresearch.com](http://license.neeveresearch.com). Once you have accepted the license agreement you will be provided with a username and password for our release repositories. Add your repository credentials to your $M2_REPO/settings.xml:

    ```xml
    <servers>
      <server>
        <id>neeve-licensed-milestones</id>
        <username>YOUR_USERNAME</username>
        <password> YOUR_PASSWORD </password>
      </server>
      <server>
        <id>neeve-licensed-releases</id>
        <username>YOUR_USERNAME</username>
        <password> YOUR_PASSWORD </password>
      </server>
    </servers>
    ```

    **BEHIND A FIREWALL?**: If you are behind a corporate firewall that blocks access to our nexus server, you can also download a distribution to install jars into your local repository. See the [X Platform Release Notes](https://docs.neeveresearch.com/display/XPD/X+Platform+3.2.1#XPlatform3.2.1-BlockedByaFirewall?) for the version of the platform you are using for more details. 
    
3.  Build (from cloned root folder)
    ```sh
    mvn clean install
    ```

The build will have run a unit test which runs all of the applications in the same jvm. You can run the unit test from your IDE as well just like any other JUnit test (see [source](https://github.com/neeveresearch/nvx-app-hornet-tick-to-trade/blob/master/src/test/java/com/neeve/tick2trade/TestMessageFlow.java)]. This is a good way to play around with the application - right from the comfort of your IDE. The unit test runs using the desktop profile found in the conf/profiles folder. If you are looking to evaluate performance or something a bit more 'real world', You can use the direct or activemq profiles (described below) to run the test with each application running in its own process. 

Metrics
=======

### Tick To Trade
The time from when the ems makes a decision based on market data until that decision is dispatched to the market.
![Tick To Trade](https://github.com/neeveresearch/nvx-app-hornet-tick-to-trade/blob/master/docs/tick-to-trade-flow.png)

Running
=======
### Profiles

A big advantage of writing applications on the X Platform is that there is no infrastructure bleed in the domain code. X Platform Applications can thus be configured at runtime to run in very different topologies and environments with no code changes - which is very useful during different stages of development, testing and deployment. The Tick To Trade application is packaged with 3 different configuration profiles that are useful in evaluating different aspects of the platform:

* **The desktop profile** Allows you to run in a single process from your desktop or IDE using an in memory loopback bus.
* **The direct profile** For evaluating performance this configuration uses zero garbage direct p2p connections.  
* **The activemq profile** For evaluating reliability, this configuration uses Guaranteed messaging enabling you to evaluate failover and reliability. 

### Running On Your Desktop
The easiest way to run the application is to simply run ```mvn clean install``` which run the application as a unit test as part of the build. You can run the from your IDE as well by running the [TestMessageFlow](https://github.com/neeveresearch/nvx-app-hornet-tick-to-trade/blob/master/src/test/java/com/neeve/tick2trade/TestMessageFlow.java) unit test which runs all of the application components in a single JVM making it easy to debug the entire flow. 

### Running in distributed servers and VMs 
For the below profiles it is recommended that you run on 3 linux servers. 

#### Running With Direct (point to point) Connections:
The direct profile launches each application in its own server and jvm. It uses the platform's direct message bus binding which establishes point to point tcp connections between applications. The direct profile is useful for evaluating platform performance because the direct binding is a high performance, zero garbage binding. However because the direct binding doesn't currently support Guaranteed messaging it cannot be used to test reliability as messages can be dropped during failover.

As this profile is intended to be used for performance testing it is best if you have 3 
reasonably powerful, multi-socket, multi-core 64 bit linux boxes with a decent network. 

In the target directory after building you will find a bundled distribution called nvx-app-hornet-tick2trade-*-bundle-run.tar.gz. Copy this to your 3 servers and extract it:

```sh
tar -xvf nvx-app-hornet-tick2trade-*-bundle-run.tar.gz
```

See the [readme.txt](https://github.com/neeveresearch/nvx-app-hornet-tick-to-trade/blob/master/conf/profiles/direct/readme.txt) in conf/profiles/direct/readme.txt for instructions
on how to configure for your environment. Once configured launch each of the applications
as follows:

 1. Launch the market simulator from server 1:

    ```sh
    numactl -m0 ./market.sh direct
    ```

 2. Launch the primary ems instance from server 2: 

    ```sh
    numactl -m0 ./ems1.sh direct
    ```
You will see several garbage collections occur as preallocated order state is promoted to the tenured generation. Wait until you see ```[AepEngine<ems>] Engine started [Clustered, Primary] (ICR Role=null)``` before moving to step 3.

 3. Launch the secondary ems instance from server 3:

    ```sh
    numactl -m0 ./ems2.sh direct
    ```
    Wait until you see that the ems2 server has become a backup by looking for the message:
    
    > [AepEngine<ems>] Engine started [Clustered, Backup] (ICR Role=null)
    
 4. Now start the client simulator on _server 1_ to start driving traffic:
    ```
    numactl -m1 ./client.sh direct
    ```

It is important that client and market process are on the same server to capture accurate end to end latencies. 

You will see stats being reported in the market and ems1 server's window. 

Time from 'market tick' to message being written to wire (in microseconds):

> In Proc Tick To Trade(interval):  [sample=5012, min=25 max=35 mean=27 median=27 75%ile=28 90%ile=29 99%ile=32 99.9%ile=34 99.99%ile=34]

Time from order receipt to order being dispatched to market (the in process time in microseconds):

> In Proc Time To First Slice(interval): [sample=5012, min=60 max=81 mean=65 median=65 75%ile=66 90%ile=69 99%ile=74 99.9%ile=79 99.99%ile=80]
   
In the market server's window you will see:

The Time To first slice... The time from which the client sent the order to the time it makes it to the market (in microseconds):

> Time To First Slice(interval): [sample=5004, min=102 max=126 mean=107 median=106 75%ile=109 90%ile=112 99%ile=118 99.9%ile=123 99.99%ile=125]

After initial warmup you should see median latencies stabilize. On a well tuned set of servers, you should be able to see the whole batch of 2 million messages sent without any latency spikes. This is possible because the applications run with
virtually zero garbage. 

#### Running With ActiveMQ (JMS):
The activemq profile launches each application in its own server and jvm. It can be used to evaluate failover and reliability. Because the activemq client is not zero garbage and the PERSISTENT delivery mode in JMS 1.1 is synchronous, it isn't a good profile for evaluating performance, but it is an easy way to work with a reliable messaging broker. 

> *In a latency critical production environment an application would use a low latency messaging backbone such as Solace. [Contact](mailto:contact@neeveresearch.com) Neeve for more information on supported low latency messaging providers.*

For this profile it is best if you have 3 reasonably powerful, multi-socket, multi-core server boxes. In the target directory after building you will find a bundled distribution called nvx-app-hornet-tick2trade-<version>-bundle-run.tar.gz. Copy this to your 3 servers and extract it:

```sh
tar -xvf nvx-app-hornet-tick2trade-*-bundle-run.tar.gz
```

To run with ActiveMQ you will also need to have an ActiveMQ broker running somewhere that is accessible to your server machines. See the [readme.txt](https://github.com/neeveresearch/nvx-app-hornet-tick-to-trade/blob/master/conf/profiles/activemq/readme.txt) for instructions on on how to configure your environment. 

The instructions for running with activemq are the same as for direct, except that `direct' should be replaced with 'activemq' on the command line. Additionally, you will likely want to delete any durable subscriptions left over from previous test runs before running each round of tests. This can be done by connecting to your broker with http://\<activemqhost\>:8161/admin/subscribers.jsp and deleting durable subscriptions. 

1. Launch the market simulator from server 1:
    
    ```sh
    numactl -m0 ./market.sh activemq
    ```
2. Launch the primary ems instance from server 2:

    ```sh
    numactl -m0 ./ems1.sh activemq
    ```
You will see several garbage collections occur as preallocated order state is promoted to the tenured generation. Wait until you see ```[AepEngine<ems>] Engine started [Clustered, Primary] (ICR Role=null)``` before moving to step 3.
3. Launch the secondary ems instance from server 3:

    ```sh  
    numactl -m0 ./ems2.sh activemq
    ```   
    Wait until you see that the ems2 server has become a backup by looking for the message:

    > [AepEngine<ems>] Engine started [Clustered, Backup] (ICR Role=null)

4. Now start the client simulator to start driving traffic:

    ```sh
    numactl -m1 ./client.sh activemq
    ```

You will see stats being reported in the market and ems1 server's window. The ActiveMQ JMS client is not zero garbage so the performance profile running with it will not be as smooth as running with direct connections, additionally the ActiveMQ profile is tuned to send at a lower rate because of the synchronous nature of JMS. You can change client.conf, market.conf, ems1.conf and ems2.conf to set simulator.qos=BestEffort which effectively changes the delivery mode to NON_PERSISTENT and eliminates the use of durable subscribers. This will allow you to push more messages through the system at better latencies (at the cost of reliability).

To test failover, you can kill the primary server, ems1, and observe that messaging continues uninterrupted. Latencies will actually go down in this case because without a backup the primary ems server will not be replicating transactions to its peer ... which, of course, comes at the cost of high availability.  
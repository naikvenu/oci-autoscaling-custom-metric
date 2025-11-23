

<h1>Compute Instance Custom Metric based Autoscaling using Serverless Functions</h1>


This document provides a detailed guide for implementing Custom Metric-based Autoscaling using Serverless Functions. 
While OCI Autoscaling inherently allows for automatic adjustments of compute instances in an instance pool based on default metrics like CPU and Memory utilization, there might be scenarios where customizations are necessary. In cases where scaling decisions are based on application-specific metrics (custom metrics), this documentation offers a specialized approach that deviates from the out-of-the-box features. 
This approach ensures adaptability to unique requirements, enabling efficient scaling decisions tailored to specific application needs, complementing the default autoscaling capabilities provided by OCI.

[toc]

# SOLUTION ARCHITECTURE

![Architecture](images/autoscaling.jpg)

1. As per the architecture, we will use Oracle Linux 8 image and install and configure all the required dependencies using a cloud-init script supplied with this repository.
2. We will need to create an instance configuration and supply a cloud init script when promped under Advance Configuration options.
3. The cloud init script will perform management agent installation, installation of required exporters, configuring mgmt agent to scrape prometheus metrics exposed by exporters.
4. Using the OCI console we will then define an Alarm rule to be triggered based on the custom metric threshold.
5. We shall create a Serverless Functions app using the OCI console and deploy 2 functions: scale-out and scale-in. Also, configure the required parameters.
6. Create 2 notification topics: One for scale out and the other for scale in. scale-out Function subscribers to scale-out topic and scale-in to scale-in topic.

High level Flow: When the custom metric 'apache_accesses_total' rate per minute (in short, the requests per minute) crosses the threshold mark a trigger would be sent to notifications and the function is invoked. The function does required checks before scaling.

The following steps walks through the details of the implementation:

# INSTANCE CONFIGURATION

Firstly, create an instance configuration using these [steps](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/creatinginstanceconfig.htm)

Note: Select Oracle Linux 8 as your image, add your ssh keys and click advanced options to add apache_cloud_init.sh script from this repository.

# PREPARE YOUR OBJECT STORAGE BUCKET

The cloud init script refers to an object storage bucket named ‘artifacts’ to download all the packages.
Create a new bucket name ‘artifacts’ and add the following packages:

-	Management Agent RPM (Package). OCI Console -> Management Agent -> Download Agent RPM , Rename it to oracle.mgmt_agent.rpm
-	Create a new Management Agent Data Key and download key to file and name it as input.rsp and add it to artifacts bucket.
-	Download [Apache exporter](https://github.com/Lusitaniae/apache_exporter/releases/download/v1.0.3/apache_exporter-1.0.3.linux-386.tar.gz) , extract the executable and add it to the bucket.
-	Download [Node exporter](https://github.com/prometheus/node_exporter/releases/download/v1.7.0/node_exporter-1.7.0.linux-386.tar.gz) , extract the executable and add it to the bucket.

The artifacts bucket after uploading all the required packages would look like this:

![Objects](images/bucket-objects.jpg)

# INSTANCE POOL

Create an instance pool using the instance configuration created in the previous step. Refer [this](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/creatinginstancepool.htm) document if required. 
Select a size of 2 as this is minimum required by the scaling function.

# ATTACH OCI LOAD BALANCER

Follow the steps provided [here](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/updatinginstancepool_topic-To_attach_a_load_balancer_to_an_instance_pool.htm) to attach a load balancer to your instance pool.

# ACCESS THE APPLICATION

On your browser access the application using load balancer or instance public IP 
http://Load-Balancer-IP/

You should see an output like this:

![Application](images/app.jpg)
 
# DEPLOY OCI SERVERLESS FUNCTION

Create Serverless Functions Application:

In the OCI Console, open the navigation menu and click Developer Services. Under Functions, click Applications. and Create Application.
Refer [this](https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionscreatingapps.htm) doc for reference.
Follow the instructions on the screen. Use Generic_X86 as the shape of the Fn.
    
Click on getting started tab and follow 'Setup fn CLI on Cloud Shell'. Open Cloud shell and perform the steps as per the instructions. 
    
Clone or Copy [this](https://orahub.oci.oraclecorp.com/japac-ce-coe/oci-autoscaling-custom-metric/-/tree/main/) repository from cloud shell: 

```
$ cd scale-out-Fn
$ fn list apps
$ fn -v deploy --app <app-name>
	
$ cd scale-in-Fn
$ fn list apps
$ fn -v deploy --app <app-name>
```
 
Configure Functions Application

```
INSTANCE_POOL_INCREMENT_SIZE 2
INSTANCE_POOL_MIN_SIZE	1	
INSTANCE_POOL_MAX_SIZE	10
INSTANCE_POOL_ID  <pool-id>
```


Configure Functions Logs
	  
    Under Functions -> Click on logs and enable logging. Select or create a new log group and log name as per instructions.

# CREATE NOTIFICATIONS TOPIC 

  Scale Out Topic
    
    OCI console -> OCI Notifications -> Create scale-out topic.

Add Subscription as scale-out Function created from previous step.

  Scale In Topic
    
    OCI console -> OCI Notifications -> Create scale-in topic.

Add Subscription as scale-in Function created from previous step.

# ALARM DEFINITIONS 

At this point you shall see the metrics flowing through to OCI monitoring. Check the following:

OCI console -> OCI monitoring -> Metrics Explorer -> apache_mod_stats (namespace) -> apache_accesses_total (metric) and check if you see the data points.

If yes, then proceed to creating Alarm definitions.

## Scale-out Alarm:

1. OCI console -> OCI monitoring -> Create scale-out Alarm. 
2. Choose apache_mod_stats (namespace) -> apache_accesses_total (metric) -> Statistics as rate of change.
3. Choose 5 minute intervals
4. Choose a threshold value of 500 for the testing.
5. Select target as scale-out notification topic.


## Scale-in Alarm:

1. OCI console -> OCI monitoring -> Create scale-in Alarm. 
2. Choose apache_mod_stats (namespace) -> apache_accesses_total (metric) -> Statistics as rate of change.
3. Choose 5 minute intervals
4. Choose a threshold value of 100 for the testing.
5. Select target as scale-in notification topic.

# TEST SCALING

For load testing, create another instance and call it load generator

```
$ sudo dnf install -y httpd
```

We can use apache benchmark tool to introduce some load:

```
$ ab -n 5000 -c 50 http://Load-Balancer-IP:80/index.php
-n indicates the number of requests
-c is the concurrency
```

Observe the instance pool scaling operations. Optionally, we can also check Functions logs and verify the details of the scaling operation.



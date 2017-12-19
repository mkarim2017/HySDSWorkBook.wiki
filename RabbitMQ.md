# Introduction

Mozart RabbitMQ provides Web Interface for user to get detail information about the jobs that are in queue now.

# How to Access

To access the Facet Search, go to the following address in your web browser:
```
https://<mozart_instance>:15672/#/queues
```


Please check the following wiki for details about starting those services:
https://github.com/hysds/hysds-framework/wiki/Cluster-Setup

## Login Page

If you are not not already logged in, this is the first page you will see.

![](images/RabbitMQ_login.png)

Input your username and password and hit log in. 

## RabbitMQ Main Dashboard
After logging in user gets the main dashboard where overview of the all the queues including statistical data is available.
![](images/RabbitMQ_Overview.png)

User can select specific tabs to get details information of that topic. 

## RabbitMQ Queues

![](images/RabbitMQ_queue_all.png)

User can click on specific Queue to get detail info about the Queue

![](images/RabbitMQ_queue_details.png)

User can also can add a new queue, by selecting "Add Queue" button:

![](images/RabbitMQ_Add_queue.png)

Dataset processed:

![](images/RabbitMQ_Queue_dataset_processed.png)

## RabbitMQ Channels:

![](images/RabbitMQ_channels_all.png)

User can select any channel to get details about the channel:

![](images/RabbitMQ_channel_details.png)


## RabbitMQ Connections

![](images/RabbitMQ_connections_all.png)

User can select any connection to get details about the connection:

![](images/RabbitMQ_connection_details.png)

#RabbitMQ Exchanges

![](images/RabbitMQ_exchanges_all.png)


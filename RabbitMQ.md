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

## Dataset Main Dashboard
After logging in user gets the main dashboard where all the ingested datasets are listed and displayed. It gives user option to run advanced queries on the datasets using the links listed in the left panel.

![](images/RabbitMQ_queue_all.png)

![](images/RabbitMQ_queue_details.png)


![](images/RabbitMQ_Add_queue.png)

![](images/RabbitMQ_Queue_dataset_processed.png)


![](images/RabbitMQ_channels_all.png)

![](images/RabbitMQ_channel_details.png)

![](images/RabbitMQ_connections_all.png)

![](images/RabbitMQ_connection_details.png)

![](images/RabbitMQ_exchanges_all.png)

In the left panel user can see information about the ingested datasets and they can browse, query and view details about the datasets based on:
* type: datasets based on products. Selecting this link will show details about all the data belongs to that product.
* dataset: for selecting data for one or more particular datasets
* dataset version
* start date
* continent
* country
* region
* subregion
* city
* level

User can also sort based on count or create OR rules and select Range for the query. For example, if I want to get the ....

## Other Functionalities:

![](images/tosca_facet_search_button1.png)

User can refresh the dashboard by clicking on 'x' button.

![](images/tosca_facet_button.png)

Generally each page shows 10 data. If the number of data is more than 10, user can use 'next' and 'back' button to browse through data.

### Trigger Rules

![](images/tosca_facet_trigger_rules.png)

### On Demand

![](images/tosca_facet_on_demand.png)


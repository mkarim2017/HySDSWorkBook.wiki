# Introduction

Mozart ElasticSearch provides Web Interface for user to search for any dataset that have been ingested by HySDS system, browse/sort/count them based on type,  create jobs etc

# How to Access

To access the Facet Search, go to the following address in your web browser:
http://<mozart_ip>:9200/_plugin/head/

To be able to access the Facet Search:
* Mozart must be running. 
* Mozart Elasticsearch must be up

Please check the following wiki for details about starting those services:
https://github.com/hysds/hysds-framework/wiki/Cluster-Setup

## Elastic Search Main Dashboard
After logging in user gets the main dashboard where all the ingested datasets are listed and displayed. It gives user option to run advanced queries on the datasets using the links listed in the left panel

![](images/mozart_es_overview.png)

## Browse
![](images/mozart_es_browser.png)

## Indices

![](images/mozart_es_indices.png)

![](images/mozart_es_new_index.png)

## Structured Query
![](images/mozart_es_structered_query.png)
# Back End Architecture

***

## High Level Diagram
![](https://github.com/mdazizulhaq77/Backend-Architecture-to-Handle-large-volume-of-data/blob/master/Backend%20System%20(1).png)

* 1. handle large write volume: Billions write events per day.

This usually happens during collection of input data. Input data can be stored on file or in Database. I prefer to store in flat file for less overhead. In order to handle large volume of write operation, file can be memory mapped. It will decrease number of write system call of operating system and buffer copy between kernel space and user space. Node JS can be used to reduce waiting time for the completion data collection request.  

* 2. handle large read/query volume: Millions merchants want to get insight about their business. Read/Query patterns are time-series related metrics.

For faster Query of time series related matrix data must be indexed and  sharded with appropriate shard key. A simple shardkey can be(Key, Date) where key can be any useful report. For example Google Anaylytics like system you want to know "How many people view page X on date Y". In this case shard key is (page, date). It will make the query much faster as query load is distributed among the mongodb shards.

* 3. provide metrics to customers with at most one hour delay.

The design will maximum use of available hardware top provide matrix every hour. If it fails scaling is necessary in data processing (Hadoop) layer.

* 4. run with minimum downtime.

High availability Cluster has to be configured in different level. Hadoop has builtin redundancy. So, masternode and datanode failure will be handled by hadoop. In storage level, MongoDB replica set provide redundancy in Database. For middleware Linux high availability cluster can be used.   

* 5. have the ability to reprocess historical data in case of bugs in the processing logic.

Backend batch process should be able to run for individual date or period. When rerunning for previous date, system will revert to previous state. For example, a report like "How many people view page X on month Y", if this report is already generated it can not be reverted to a specific date. Backup of input files and database should be taken in order to allow the system rerunning for previous date. 





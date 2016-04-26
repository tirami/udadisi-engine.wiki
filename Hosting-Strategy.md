A hosting strategy for running Udadisi on Amazon Web Services

Udadisi runs on a service orientated architecture. It is divided into 3 main parts: 

* Miners - periodically scan sources on the web for data and posts results to the engine
* Engine - stores results from miners in a database, manipulates the data, and publishes it as a JSON API
* Front end - consumes the JSON API and visualises the results

The figure below shows the architecture and which services are used to host each part: 

![hosting / architecture diagram](https://raw.githubusercontent.com/tirami/udadisi-engine/master/hosting.jpg)

The front end, engine, and each miner run on separate Elastic Compute Cloud (EC2) instances. These can all be t2.micro instances apart from the engine’s instance. 

The engine requires the most resources and performs badly on t2.micro. We recommend using a t2.medium instance or higher. 

The database instance is currently a Relational Database Service (RDS) db.t2.micro instance with a PostgreSQL databse. As far as we have observed this has worked well. 

The code for each of these parts is available from:  

Engine:  https://github.com/tirami/udadisi-engine

Frontend:  https://github.com/tirami/udadisi-frontend

Twitter Miner: https://github.com/tirami/udadisi-twitter

Web & RSS Miner:  https://github.com/tirami/udadisi-rss
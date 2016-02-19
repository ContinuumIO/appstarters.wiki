Thinking about IST Research's Scrapy cluster as a starting point: http://scrapy-cluster.readthedocs.org/en/latest/topics/overview.html

Requires:
  * Workers:
    * Scrapy
    * Python 2.7
  * Job control server:
    * Redis (can we swap out for elasticsearch?  Do we care?)
    * Kafka
    * Zookeeper

Obtaining prereqs:
  * Kafka and zookeeper: https://github.com/spotify/docker-kafka
  * Redis: https://hub.docker.com/_/redis/
  * Scrapy/Python2.7: https://hub.docker.com/r/cioappstarters/scrapy/
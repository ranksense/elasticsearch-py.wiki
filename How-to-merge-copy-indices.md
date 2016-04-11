https://github.com/ranksense/elasticsearch-py/blob/master/elasticsearch/helpers/__init__.py#L307
 
GitHub
elastic/elasticsearch-py
elasticsearch-py - Official Python low-level client for Elasticsearch.
```
from elasticsearch import Elasticsearch
from elasticsearch.helpers import reindex
es = Elasticsearch()
reindex(es, 'ibm-2016.04.11', 'logstash-2016.04.11', chunk_size=50)
```
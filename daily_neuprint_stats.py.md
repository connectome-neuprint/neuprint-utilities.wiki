This program is run once a day via crontab, just before midnight.

## Stored data
Data is stored in JSON format in the Configuration system:
* Configuration: neuprint_hemibrain
* Key date in YYYY-MM-DD format

Here is an [example](http://config.int.janelia.org/config/neuprint_hemibrain/2019-04-03)

Two classes of data are stored:
### Top-level
This is a small set of neuron metrics extracted from NeuPrint via Cypher query:
- 0.5assign: ```{"cypher": "MATCH (n:`hemibrain-Neuron`{status:'0.5assign'}) RETURN count(n)"}```
- anchor: {"cypher": "MATCH (n:`hemibrain-Neuron`{status:'Anchor'}) RETURN count(n)"}
- traced: ```{"cypher": "MATCH (n:`hemibrain-Neuron`) WHERE (n.status=\"Roughly traced\" OR n.status=\"Prelim Roughly traced\" OR n.status=\"Traced\") RETURN count(n)"}```
This program is run once an hour via crontab.

## Stored data
Every hour, an entry is made into the nptest* index of ElasticSearch with metrics data in three categories:

### Neurons
These numbers are retrieved from NeuPrint via a Cypher query for number of neurons for a specified status. Here is an example query for the number of traced neurons:

```{"cypher": "MATCH (n:`hemibrain-Neuron`{status:'Traced'}) RETURN count(n)"}```

The following metrics are stored:
- NEURONS_0.5assign
- NEURONS_anchor
- NEURONS_leaves
- NEURONS_orphan
- NEURONS_orphan_hotknife
- NEURONS_prelim_roughly_traced
- NEURONS_roughly_traced
- NEURONS_traced
- NEURONS_unimportant

NEURONS_TOTAL_traced is also stored, and is the sum of NEURONS_prelim_roughly_traced, NEURONS_roughly_traced, and NEURONS_traced.

### Totals
Total metrics for synapses are retrieved complete and traced statuses, and further subdivided into pre- and postsynaptic metrics.
"Traced" synapses are in one of the following statuses:
- Prelim Roughly traced
- Traced
- Roughly traced

"Complete" synapses include "Traced" synapses plus synapses with the status "Leaves". These are stored in the following metrics:
- TOTAL_pre_complete
- TOTAL_pre_traced
- TOTAL_post_complete
- TOTAL_post_traced

The metrics above are summations of individual numbers from NeuPrint. Below is a sample query for presynaptic with status "Roughly traced":

```{"cypher": "MATCH (n:`hemibrain-Neuron`{status:'Roughly traced'})-[:Contains]->(:SynapseSet)-[:Contains]->(s:PreSyn) RETURN count(s)"}```

Total pre- and postsynaptic fragments are retrieved from NeuPrint via a Cypher query:

```{"cypher": "MATCH (n:Meta:hemibrain) RETURN n.totalPreCount, n.totalPostCount"}```

These are stored in three metrics:
- TOTAL_pre
- TOTAL_post
- TOTAL_synapses, which is the sum of TOTAL_pre and TOTAL_post

Four additional metrics are stored:
- TOTAL_complete = TOTAL_pre_complete + TOTAL_post_complete
- TOTAL_traced = TOTAL_pre_traced + TOTAL_post_traced
- TOTAL_pre_complete_percent is TOTAL_pre_complete as a percentage of TOTAL_pre
- TOTAL_post_complete_percent is TOTAL_post_complete as a percentage of TOTAL_post

### Incomplete
Three metrics are stored:
- INCOMPLETE_pre = TOTAL_pre - TOTAL_pre_complete
- INCOMPLETE_post TOTAL_post - TOTAL_post_complete
- INCOMPLETE_synapses = TOTAL_synapses - TOTAL_complete

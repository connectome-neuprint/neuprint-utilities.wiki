This program is run once a day via crontab, just before midnight.

## Stored data
Data is stored in JSON format in the Configuration system:
* Configuration: neuprint_hemibrain
* Key date in YYYY-MM-DD format

Here is an [example](http://config.int.janelia.org/config/neuprint_hemibrain/2019-04-03)

Two classes of data are stored:
### Top-level
This is a small set of neuron metrics retrieved from NeuPrint via Cypher query:
- 0.5assign: ```{"cypher": "MATCH (n:`hemibrain-Neuron`{status:'0.5assign'}) RETURN count(n)"}```
- anchor: ```{"cypher": "MATCH (n:`hemibrain-Neuron`{status:'Anchor'}) RETURN count(n)"}```
- traced (broken down into presynaptic ans postsynaptic): ```{"cypher": "MATCH (n:`hemibrain-Neuron`) WHERE (n.status=\"Roughly traced\" OR n.status=\"Prelim Roughly traced\" OR n.status=\"Traced\") RETURN count(n)"}```

### ROIs
First, top-level ROIs are retrieved:
```{"cypher": "MATCH (n:Meta:hemibrain) RETURN n.superLevelRois"}```

Next, a list of pre- and postsynaptic counts for each ROI is retrieved:
```{"cypher": "MATCH (n:Meta:hemibrain) RETURN n.roiInfo"}```

For each ROI in the first list retrieved, four metrics are retrieved (ROI "LO" is used as an example below):
- 0.5assign: ```{"cypher": "MATCH (n:`hemibrain-Neuron`{`LO`:true}) WHERE n.status=\"0.5assign\" RETURN count(n)"}```
- Anchor: ```{"cypher": "MATCH (n:`hemibrain-Neuron`{`LO`:true}) WHERE n.status=\"Anchor\" RETURN count(n)"}```
- Complete: ```{"cypher": "MATCH (n:`hemibrain-Neuron`{`LO`:true}) WHERE (n.status=\"Roughly traced\" OR n.status=\"Prelim Roughly traced\" OR n.status=\"Traced\" OR n.status=\"Leaves\") RETURN count(n)"}```
- Traced: ```{"cypher": "MATCH (n:`hemibrain-Neuron`{`LO`:true}) WHERE (n.status = \"Roughly traced\" OR n.status = \"Prelim Roughly traced\" OR .status = \"Leaves\" OR n.status = \"Traced\") WITH apoc.convert.fromJsonMap(n.roiInfo) AS roiInfo RETURN sum(roiInfo.`LO`.pre), sum(roiInfo.`LO`.post)"}```

Two additional metrics are stores for each ROI:
- presynaptic_total: presynaptic count from query above
- postsynaptic_total: postsynaptic count from query above

Each individual ROI is stored as below:
```
"(L)AL": {
"0.5assign": 4005,
"anchor": 1029,
"complete": 1064,
"postsynaptic": 291874,
"postsynaptic_total": 903654,
"presynaptic": 75429,
"presynaptic_total": 168099
}
```
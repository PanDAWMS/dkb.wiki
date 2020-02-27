## Overview

Currently, DKB uses [elasticsearch](https://www.elastic.co/elasticsearch) as a final storage, mapping can be found in [here](../../../dkb/blob/master/Utils/Elasticsearch/mapping/tasks.mapping). A single index (name?) stores 2 types of documents: `task` and `output_dataset`. The following tables list fields of the documents.

Columns:
* Field name
* Source from which system the information is retrieved (derivative means that it is not present in any source and is constructed from other fields)
* Comment
* Value - how the field is calculated

## Tasks

Documents of type `task` represent the tasks processing ATLAS' data.

|Field name|Source|Comment|Value|
|---|---|---|---|
|architecture|Oracle|
|campaign|Oracle|
|chain_data|Oracle|List of ids of all tasks in a chain that ends with this task|
|core_count|Oracle|
|ctag|Oracle|
|description|Oracle|
|end_time|Oracle|
|energy_gev|Oracle|
|geometry_version|Oracle|
|hashtag_list|Oracle||String is lowercased and split into a list|
|n_events_per_job|Oracle|
|n_files_per_job|Oracle|
|n_files_to_be_used|Oracle|
|output_formats|Oracle||String is split into a list|
|phys_group|Oracle|
|pr_id|Oracle|
|primary_input|Oracle|
|processed_events|Oracle|
|project|Oracle|
|requested_events|Oracle|
|run_number|Oracle|
|start_time|Oracle|
|status|Oracle|
|step_id|Oracle|
|step_name|Oracle|
|subcampaign|Oracle|
|task_timestamp|Oracle|
|taskid|Oracle|
|taskname|Oracle|
|ticket_id|Oracle|
|total_events|Oracle|
|trans_home|Oracle|
|trans_path|Oracle|
|trans_uses|Oracle|
|trigger_config|Oracle|
|user_name|Oracle|
|vo|Oracle|
|input_bytes|Rucio|
|primary_input_deleted|Rucio|
|primary_input_events|Rucio|
|hs06|Chicago ES|
|toths06|Chicago ES|
|toths06_failed|Chicago ES|
|toths06_finished|Chicago ES|
|chain_id|Derivative|id of a chain's root|
|input_events|Derivative|
|phys_category|Derivative||Is determined by hashtag_list and taskname|
|_update_required|||True if the record is incomplete and should be updated, False otherwise

## Output datasets

TBD
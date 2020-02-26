## Overview

Currently, DKB uses [elasticsearch](https://www.elastic.co/elasticsearch) as a final storage, mapping can be found in [here](../../../dkb/blob/master/Utils/Elasticsearch/mapping/tasks.mapping). A single index (name?) stores 2 types of documents: `task` and `output_dataset`. The following tables list fields of the documents.

Columns:
* Field name
* Source from which system the information is retrieved (derivative means that it is not present in any source and is constructed from other fields)
* Stages that acquire or change the field
* Comment
* Value - how the field is calculated

## Tasks

Documents of type `task` represent the tasks processing ATLAS' data.

|Field name|Source|Stages|Comment|Value|
|---|---|---|---|---|
|architecture|Oracle|009|
|campaign|Oracle|009|
|chain_data|Oracle|009, 017|List of ids of all tasks in a chain that ends with this task|
|core_count|Oracle|009|
|ctag|Oracle|009|
|description|Oracle|009|
|end_time|Oracle|009|
|energy_gev|Oracle|009|
|geometry_version|Oracle|009|
|hashtag_list|Oracle|009, 017||String is lowercased and split into a list|
|n_events_per_job|Oracle|009|
|n_files_per_job|Oracle|009|
|n_files_to_be_used|Oracle|009|
|output_formats|Oracle|009, 017||String is split into a list|
|phys_group|Oracle|009|
|pr_id|Oracle|009|
|primary_input|Oracle|009|
|processed_events|Oracle|009|
|project|Oracle|009|
|requested_events|Oracle|009|
|run_number|Oracle|009|
|start_time|Oracle|009|
|status|Oracle|009|
|step_id|Oracle|009|
|step_name|Oracle|009|
|subcampaign|Oracle|009|
|task_timestamp|Oracle|009|
|taskid|Oracle|009|
|taskname|Oracle|009|
|ticket_id|Oracle|009|
|total_events|Oracle|009|
|trans_home|Oracle|009|
|trans_path|Oracle|009|
|trans_uses|Oracle|009|
|trigger_config|Oracle|009|
|user_name|Oracle|009|
|vo|Oracle|009|
|input_bytes|Rucio|091|
|primary_input_deleted|Rucio|091|
|primary_input_events|Rucio|091|
|hs06|Chicago ES|025|
|toths06|Chicago ES|025|
|toths06_failed|Chicago ES|025|
|toths06_finished|Chicago ES|025|
|chain_id|Derivative|017|id of a chain's root|
|input_events|Derivative|017|
|phys_category|Derivative|017||Is determined by hashtag_list and taskname|
|_update_required||019||True if the record is incomplete and should be updated, False otherwise

## Output datasets

TBD
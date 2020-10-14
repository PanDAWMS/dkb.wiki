This page provides information on development and establishment of a new instance Data Knowledge Base in a non-ATLAS related use-case -- from the use-case specifics analysis to recomendations on technical solutions.

### When to use the DKB approach

1. Metadata are Big Data in the terms of 3V:
    * **V**olume, **V**elocity (original storages are optimized for daily routine operations, not for analytical tasks);
    * **V**ariety (metadata are spread across multiple sources);
1. Analytical tasks requirements cannot be fulfilled with the original infrastructure (or require new development for every new task).

### Use-case analysis

1. Develop the information model: concepts, relationships, attributes.
1. Analyze metadata usage scenarios (in terms of the model):
    * object(s) selection:
      * lookup by primary key;
      * search by pre-defined (set of) attributes;
      * search by arbitrary (set of) attributes;
      * search by links between objects (one-to-one, one-to-many, many-to-many);
    * attribute(s) values aggregation over selected objects;
    * time series aggregation;
    * (aggregated) time series analysis;
    * ...
1. Estimate metadata volumes.

### Integrated metadata storage

1. Choose metadata storage/query technology(-ies).
1. Develop the storage/indexing schema(s):
    * denormalizing the information model with respect to the 
1. Install.
1. Configure (load schema(s), etc).

### ETL process(es)

1. Analyze metadata sources.
1. Identify primary source(s) and their relationships.
1. Develop the ETL process(es)' scheme (steps definition):
    * (E)xtraction of new/updated records from the primary source;
    * (T)ransformations:
      * extraction of related information from a secondary source;
      * calculation of derived values and surrogate keys generation;
      * format conversion;
    * (L)oad to the final storage.
1. Install `pyDKB` library (see [instructions](https://github.com/PanDAWMS/dkb/blob/0f20498b2c5297ce5e977017b698959dc439dd33/Utils/Dataflow/README#L40-L68)).
1. Implement ETL steps (independently, as standalone programs sharing only input/output data format):
    * for E-stage: see example ([Oracle Connector](https://github.com/PanDAWMS/dkb/tree/0f20498/Utils/Dataflow/data4es-nested/009_oracleConnector));
    * for T-stage: see `pyDKB` [quickstart guide](https://github.com/PanDAWMS/dkb/blob/0f20498b2c5297ce5e977017b698959dc439dd33/Docs/build/pdf/DKB.pdf);
    * for L-stage: see example ([ES data load](https://github.com/PanDAWMS/dkb/tree/0f20498b2c5297ce5e977017b698959dc439dd33/Utils/Dataflow/data4es-nested/069_upload2es)).
1. Chain steps (according to the ETL process(es) scheme(s)):
    * for shell pipeline scenario: see example ([ETL process start scenario](https://github.com/PanDAWMS/dkb/blob/0f20498b2c5297ce5e977017b698959dc439dd33/Utils/Dataflow/data4es-nested/run/data4es-start)).
1. Schedule ETL processes execution.

### Consistency checks

1. Develop ET[L] process(es) for consistency checks:
    * steps:
      * (E)xtraction of identifiers and (minimal set of) update marker attribute(s) (timestamp, status, ...) of new/updated items:
        * make sure it can skip ones updated after the latest run of the main ETL process;
      * (T)ransformation:
        * extention with values from the final storage;
        * consistency check (filter for items with inconsistent values);
      * (L)oad to administrator notification system (can be omitted to make use of cron daemon e-mail notifications);
    * chain:
      * for shell pipeline scenario relying ob cron daemon notifications: see example ([consistensy check scenario](https://github.com/PanDAWMS/dkb/blob/0f20498b2c5297ce5e977017b698959dc439dd33/Utils/Dataflow/data4es-nested/run/data4es-consistency-check)).
1. Schedule checks execution.

### User interface

1. Wrap common metadata usage scenarios into a set of parametric requests.
1. Implement the requests (e.g. as REST API server methods).
1. Add Web GUI, if required (most likely, there already is (are) some GUI(s), which can be extended with the new functionality or can make use of it for better performance of existing pages).
**Use Case**: We would like to migrate existing data in the [[Metadata Repository|Glossary#metadata-repository]], e.g., [[Resources|Glossary#data-resource]], [[Configurations|Glossary#configuration]], [[Projects|Glossary#project]], into a newer state of the Metadata Repository, e.g., after the inbuilt [[Schemata|Glossary#schema]] have been upgraded.

Following steps could be done to achieve a new, consistent state in the Metadata Repository:

1. Dump all Projects, [[Data Models|Glossary#data-model]], Resources and Configurations as JSON via their respective APIs
2. Upgrade the system (incl. a new initial state of the Metadata Repository (["init SQL" script](https://github.com/dswarm/dswarm/blob/builds/unstable/persistence/src/main/resources/init_internal_schema.sql) etc.))
3. Run a script that does the following
    1. (Re-)Create all Resources and Configurations from their JSON files via their respective APIs
    2. (Re-)Create all Data Models from their JSON files via its respective API
        1. Replace their Schemata with a current state of the Schemata (from the Metadata Repository), if they are an inbuilt Schemata
        2. (Re-)Create the Schemata (incl. [[Attribute Paths|Glossary#attribute-path]] etc.) if they are no inbuilt Schemata
        3. (Re-)Create all Data Models with their updated Schemata
    3. (Re-)Create all Projects from their JSON files via its respective API
        1. Replace their Data Models (Input Data Model and Output Data Model) with a current state of the Data Models (from the Metadata Repository)
        2. Replace the Attribute Paths of the [[Mappings|Glossary#mapping]] with a current state of the Attribute Path (from the Metadata Repository)
        3. (Re-)Create all Projects with their updated parts
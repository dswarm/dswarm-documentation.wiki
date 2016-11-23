The currently released version of d:swarm serves purposes of demonstration and testing and is meant to validate the working principles of the web-based graphical user interface - the Backoffice.

## Modelling Features

At the stage of the current release you can model these [ETL processes](http://en.wikipedia.org/wiki/Extract,_transform,_load):

1. [[Import sample data resources|Import Sample Data]] in CSV, XML and JSON to d:swarm. Note: [[data resources|Glossary#data-resource]] that are imported with the d:swarm Backoffice should be of a small size up to 1,000 records, since they should only act as samples to verify the [[mappings|Glossary#mapping]] with its [[transformations|Glossary#transformation]]. Larger amounts of data should be processed with our [task processing unit](https://github.com/dswarm/task-processing-unit-for-dswarm).
2. [[Configure the processing of this data resource|Select Data for Schema Configuration]] to be able to convert it into a [[data model|Glossary#data-model]] following our generic [[graph data model|Graph Data Model]]. A [[configuration|Glossary#configuration]] for CSV data contains parameters such as column delimiter etc.
3. [[Create projects|Create and Edit Projects]] for bundling [[mappings|Glossary#mappings]] that can be utilised in a [[job|Glossary#job]] of a [[task|Glossary#task]] to convert the data.
4. [[Define mappings|Define Mappings]] to transform the input data following the output [[schema|Glossary#schema]].
5. Define [[data transformation routines|Design and Execute Transformations]] for each mapping using a basic set of [[transformation functions|Available Transformation Functions]].
6. [[Configure filters|Define Filters]] for the [[mapping inputs|Glossary#mapping-input]] to be able to process values selective.
7. Execute data transformations on the imported sample data while modelling and save the results in a central [[data hub|Glossary#data-hub]] following our generic graph data model.
8. [[View and explore|Graph Exploration]] the results within the graphical user interface of the graph database.
9. [[Export all data|Export Data in RDF]] of the central data hub in JSON, RDF or XML for further use.

Besides you can use the entities in the [[projects|Glossary#project]], e.g., the mappings, to execute them with larger amounts of data with help of our [task processing unit](https://github.com/dswarm/task-processing-unit-for-dswarm). This is especially recommend to apply mappings onto larger datasets.

## Functional Restriction of the Current Release

* Our design ideas for the GUI are not yet realized completely in the current release.
* A user or rights management model is not implemented yet. Consequently, all users are allowed to do everything. All users have access to all data resources imported to d:swarm and can manipulate and overwrite projects of other all other users. The data in the central [[data hub|Glossary#data-hub]] is the result of the work of all users.
* There are further functional restrictions that will be resolved in due time according to our [[outlook]].

-----------------------------------
### D:SWARM Help - Step by Step

* next: [[Import Sample Data]]
* previous: [[Overview]]
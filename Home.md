[![dswarm_logo](https://raw.githubusercontent.com/wiki/dswarm/dswarm-documentation/img/dswarm_logo.png)](http://dswarm.org "d:swarm logo")

## Introduction
[d:swarm](http://dswarm.org) is an open-source **data management platform** for knowledge workers. It can be used for lossless transformation of data from heterogeneous sources into a generic and flexible data model. The result can be utilised for feeding search engine indices or publishing it as [open data](https://en.wikipedia.org/wiki/Open_data).

d:swarm is a **middle ware solution**. It forms the basis of all data management processes in a library or any other (cultural) institution dedicated to the handling of data and metadata. Structurally, d:swarm goes in between **existing data management systems** (e.g. Integrated Library Systems) and **existing front end applications** (e.g. a library catalogues or discovery systems).

[![dswarm_backoffice_webgui](http://www.dswarm.org/wp-content/uploads/2015/04/dswarm-demo_2015-04-14.png)](http://www.dswarm.org/wp-content/uploads/2015/04/dswarm-demo_2015-04-14.png "d:swarm Back Office webgui")


Finally, d:swarm is an **ETL tool with a GUI intended for knowledge workers, e.g., system librarians**. Librarians do not need to write scripts, however can create complex [[transformations|Glossary#transformation]] by Drag and Drop from a [[functions|Glossary#function]] library and configuring them in the [d:swarm Back Office](http://demo.dswarm.org). Following the concept of [community sharing](http://en.wikipedia.org/wiki/Sharing), transformations, [[mappings|Glossary#mapping]] and almost any other entity in d:swarm that could be helpful to others is designed for **reuse** (see, e.g., [Springer Journal mappings from SLUB](https://github.com/slub/dswarm-springer-journals-mappings)).

d:swarm is realized as a web application that runs in all modern web browsers. The current release of our web application is available at [http://demo.dswarm.org](http://demo.dswarm.org). We are looking forward to your feedback, your ideas, your opinions and your contributions at our [mailing list](https://groups.google.com/forum/#!forum/dswarm) or [issue tracker](https://jira.slub-dresden.de). If you want to get in touch with us, [drop us a note](mailto:team@dswarm.org) or reach out via [chat](https://gitter.im/dswarm/dswarm), please. We are glad to assist you in evaluating d:swarm.

## What is the d:swarm vision?

Start watching these two ([#1](http://prezi.com/0zh_ypsezu6i/), [#2](http://www.slideshare.net/JensMittelbach/dswarm-a-library-data-management-platform-based-on-a-linked-open-data-approach)) presentations, which summarize the vision, motivation and goals of d:swarm on an abstract level.

## What is d:swarm all about?

[D:SWARM - A Modern Data Management Approach for Library Automation](https://docs.google.com/presentation/d/1Aa_JM8YjSOF3A4LPm0ZuoFWzu5h-NN7VtygAE0WG97Q/pub?start=false&loop=false&delayms=60000#slide=id.p) is our latest talk (at ELAG 2015). See also [this record of the presentation](https://youtu.be/S2ULKhwVDYE).

## What can I do with d:swarm today?

With d:swarm in its current state you can ...
 * import and configure (example) CSV, XML and JSON [[data resources|Glossary#data-resource]] for further processing
 * create [[projects|Glossary#project]], define [[mappings|Glossary#mapping]], [[transformations|Glossary#transformation]] and [[filters|Glossary#filter]]
 * transform data
 * export data in [[JSON|JSON Flavours]], [RDF](http://en.wikipedia.org/wiki/Resource_Description_Framework) or XML (e.g., for feeding [Solr](http://lucene.apache.org/solr/) indices).

[![dswarm_workflow](https://raw.githubusercontent.com/wiki/dswarm/dswarm-documentation/img/dswarm-worflow.png)](https://raw.githubusercontent.com/wiki/dswarm/dswarm-documentation/img/dswarm-worflow.png "d:swarm workflow")

Configuring data resources, creating mappings to target schemata and exporting the transformation result can be done with the [d:swarm Back Office](http://demo.dswarm.org) web application. See our [[user guide|Overview]] for a brief manual of how to utilise the d:swarm Back Office. Example data sets (i.e. small data sets) can directly be processed within the Back Office.

Besides you can ...
  * explore the [[graph data model|Glossary#graph-data-model]] of your imported and transformed data
  
Batch-processing large amounts of data can be done with the *[Task Processing Unit](https://github.com/dswarm/task-processing-unit-for-dswarm)* for d:swarm (TPU). This part of the d:swarm data management platform was initially developed by [UB Dortmund](https://www.ub.uni-dortmund.de/). You have the choice between two options - the [*Streaming*](https://github.com/dswarm/dswarm-documentation/wiki#dswarm-streaming-variant) and the [*Data Hub*](https://github.com/dswarm/dswarm-documentation/wiki#dswarm-data-hub-variant) variant - when processing data with d:swarm via the TPU.

### d:swarm *Streaming* Variant

The d:swarm *Streaming* variant offers fast processing of large amounts of data and is applicable for many scenarios. You can already utilise it today. The *Streaming* variant simply processes the source data into our generic data format when processing the transformations and directly outputs the transformation result (as XML or various RDF serialization formats). Unlike in the *Data Hub* variant this processing variant do not support versioning/archiving (i.e. the [[data hub|Glossary#data-hub]] is not involved in this processing). See how [[SLUB Dresden employs d:swarm | D:SWARM Use Case at SLUB Dresden]] for transforming and integrating bibliographic data sources.

### d:swarm *Data Hub* Variant

The *Data Hub* variant intends to store all data (versioned) in a [[generic data format|Graph-Data-Model]] (incl. provenance etc.) in the data hub. Archiving and versioning of data is only possible with this processing variant. It could also form the basis for [[upcoming functionality | Outlook]] such as deduplication, FRBR-ization and other data quality improvements. Currently, the *Data Hub* variant tackles some scalability issues. That's why, we do not recommend to utilise it right now for large amounts of data.

[[img/dswarm-usage-variants.png]]

## ... and behind the scenes

As shown below, the overall architecture consists of three major parts: the [BackOffice web application](http://demo.dswarm.org), the [TPU](https://github.com/dswarm/task-processing-unit-for-dswarm), and the [[back end]]. The back end, in turn, consists of three modules: 
 * a [[controller]] module that controls the program flow and provides a HTTP API
 * a [[converter]] that encapsulates [Metafacture](https://github.com/culturegraph/metafacture-core) to transform data
 * and a [[persistence]] layer to access the [[metadata repository|Glossary#metadata-repository]] (currently a relational database; MySQL) and the [[data hub|Glossary#data-hub]] (currently a graph database; [Neo4j](http://www.neo4j.org)).

[![architecture](https://raw.githubusercontent.com/wiki/dswarm/dswarm-documentation/img/architecture.png)](https://raw.githubusercontent.com/wiki/dswarm/dswarm-documentation/img/architecture.png "d:swarm architecture")

Knowledge workers, e.g., system librarians, usually interact with the [BackOffice web application](http://demo.dswarm.org) and may use the [[data hub browser|Graph-Exploration]] to inspect or visualize the data stored by d:swarm. Administrators or advanced knowledge workers may make use of the TPU to execute data processing tasks on larger amounts of data. Both parts (Back Office + TPU) communicate with the d:swarm backend via the its HTTP API. A documentation of this API is provided via [[Swagger|http://swagger.io/]]. Hence it can be simply explored via the [[Swagger UI|HTTP API Discovery]]. This is a very convenient way to discover and test the back end's functionality. 

## How to get started?

Just go to [http://demo.dswarm.org](http://demo.dswarm.org) and try it out or follow the [material](http://bit.ly/2gyZV6K) (incl. VM) of our d:swarm workshop at [SWIB16](http://swib.org/swib16/programme.html#abs05). Finally you can also setup your own local installation and run it from there.

### Installation and Configuration

It might be a good idea to run d:swarm locally to get a full insight into the design and workflow of our application.
Installation instructions can be found in the [[Server Install]] guide (for production and testing the application) or [[Developer Install]] guide (for participating in d:swarm development). The [[d:swarm Configuration|dswarm Configuration]] provides details on how to configure the system. (For productive use of d:swarm see [[Server Install]].)

### Running the System

Once installed, the Back Office (usually) runs at `http://localhost:9999`. The local data hub browser may be accessed at `http://localhost:7474/browser/`. Hint: see [[Cypher Cheat Sheet]] for details on Neo4j. You may want to have a look at the [[MySQL Cheat Sheet]] for our metadata repository schema (see also our [[domain model|Domain Model]]) and use a tool of your choice to explore the database.

## Contributing

You like to contribute? Awesome!

* [[Code Repository Structure]]
* [[Code Repository Handling]]
* [Issue Tracker](https://jira.slub-dresden.de/projects/DD/issues) (register [here](https://jira.slub-dresden.de/secure/ContactAdministrators!default.jspa))
* [Mailing List](https://groups.google.com/forum/#!forum/dswarm)
* [@dswarm at Twitter](https://twitter.com/dswarm)
* [d:swarm at Google+](https://plus.google.com/+DswarmOrg1)
* [team contact](mailto:team@dswarm.org)
* [d:swarm at Gitter](https://gitter.im/dswarm/dswarm)
* [d:swarm at Slack](https://dswarm.slack.com) (you can request an invitation over [here](https://slackinvite.me/to/dswarm))

## License

All code from the repositories that belong to our project (see [[here|Code Repository Structure]]) is published under [APL2](http://www.apache.org/licenses/LICENSE-2.0) license (except of the [d:swarm Neo4j unmanaged extension](https://github.com/dswarm/dswarm-graph-neo4j), which is published under [GPL3](http://www.gnu.org/copyleft/gpl.html) license).
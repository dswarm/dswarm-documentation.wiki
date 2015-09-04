[![dswarm_logo](https://raw.githubusercontent.com/wiki/dswarm/dswarm-documentation/img/dswarm_logo.png)](http://dswarm.org "d:swarm logo")

## Introduction
[d:swarm](http://dswarm.org) is a **data management platform** that can be used for the lossless transformation of data from heterogeneous sources into a flexible ([elastic](http://en.wikipedia.org/wiki/Elasticity_%28data_store%29)) data model. This data model can serve as a single source for providing  [Linked Open Data](http://en.wikipedia.org/wiki/Linked_data) (LOD).

d:swarm is a **middle ware solution**. It forms the basis of all data management processes in a library or any other (cultural) institution dedicated to the handling of data and metadata.  Structurally, d:swarm goes in between **existing data management systems** (e.g. Integrated Library Systems) and **existing front end applications** (e.g. the library catalogue or discovery system).

[[http://www.dswarm.org/wp-content/uploads/2015/04/dswarm-demo_2015-04-14.png]]

Finally, d:swarm is an **ETL tool with a GUI for non-programmers**. Librarians do not need to write scripts, but can create complex transformations by Drag and Drop from a functions library and configuring them in the d:swarm BackOffice. Following the concept of [community sharing](http://en.wikipedia.org/wiki/Sharing), transformations, mappings and almost any other artifact in d:swarm that could be helpful to others is designed for **reuse**.

d:swarm is realized as a web application that runs in all modern web browsers. The current release of our web application is available at [http://demo.dswarm.org](http://demo.dswarm.org). If you want to participate in the tests, [drop us a note](mailto:team@dswarm.org), and we will gladly add you to the group of testers. We are looking forward to your feedback, your ideas, your opinion and your contribution at our [mailing list](https://groups.google.com/forum/#!forum/dswarm) or [issue tracker](https://jira.slub-dresden.de).

## What is the d:swarm idea?

Start watching these two ([#1](http://prezi.com/0zh_ypsezu6i/), [#2](http://www.slideshare.net/JensMittelbach/dswarm-a-library-data-management-platform-based-on-a-linked-open-data-approach)) presentations, which summarize the motivation and goals on an abstract level.

## What can I do with d:swarm today?

With the current d:swarm implementation you can ...
 * import, set up and configure [[data resources|Glossary#data-resource]]
 * create [[projects|Glossary#project]], define [[mappings|Glossary#mapping]], [[transformations|Glossary#transformation]] and [[filters|Glossary#filter]]
 * transform data
 * export data in [RDF](http://en.wikipedia.org/wiki/Resource_Description_Framework) or XML (e.g., for feeding [Solr](http://lucene.apache.org/solr/) indices).

<!--- source code for image currently stored by jan -->
[[img/dswarm-workflow-abstract.png]]

Configuring resources and creating mapping projects can be done with the [d:swarm BackOffice](http://demo.dswarm.org) web application. See our [user guide](https://github.com/dswarm/dswarm-documentation/wiki/Overview) for a brief manual of how to utilise the d:swarm BackOffice. While you can transform example data directly with the BackOffice, batch-processing large amounts of data can be done with the *[Task Processing Unit](https://github.com/dswarm/task-processing-unit-for-dswarm)* for d:swarm (TPU), initially developed by [UB Dortmund](https://www.ub.uni-dortmund.de/). When processing data with D:SWARM, you have the choice between two options - the *Streaming* and the *DataHub* version.

### d:swarm *Streaming* Version

The d:swarm *streaming* version offers fast processing of large amounts data and is sufficient for many scenarios. You may already use it today to start with as long as the work on the full *DataHub* version of D:SWARM continues. Unlike in the *DataHub* version this does not allow for versioning/archiving. See how  [[SLUB Dresden employs d:swarm | D:SWARM Use Case at SLUB Dresden]] for transforming and integrating bibliographic data sources. (Currently, streaming the export is implemented for XML, RDF will be added on demand.) 

### d:swarm *DataHub* Version

Archiving versions of the transformed data is only possible with the *DataHub* version of d:swarm, which is also the basis for [[upcoming functionality | Outlook]] such as deduplication, frbrization and other data quality improvements. While many steps into this direction have been taken, challenges remain with respect to scalability for very large datasets. See [this blog post](http://www.slub-dresden.de/blog-post-on-challenges-property-graph-handling).

<!--- source code for image currently stored by jan -->
[[img/dswarm-usage-variants.png]]

### ... and behind the scenes

As shown below, the overall architecture consists of three major parts: the [BackOffice web application](http://demo.dswarm.org), the [TPU](https://github.com/dswarm/task-processing-unit-for-dswarm), and the [[back end]]. The back end, in turn, consists of three modules: 
 * a [[controller]] module that controls the program flow and provides a HTTP API
 * a [[converter]] that encapsulates [metafacture](https://github.com/culturegraph/metafacture-core) to transform data
 * and a [[persistence]] layer to access the [[metadata repository|Glossary#metadata-repository]] (currently a relational database; MySQL) and the [[data hub|Glossary#data-hub]] (currently a graph database; [Neo4j](http://www.neo4j.org)).

[[img/architecture.png]]

Users, e.g., system librarians, usually interact with the [BackOffice web application](http://demo.dswarm.org). Just like the TPU, which batch-processes ingest, transformation and export tasks, it communicates with the d:swarm backend via the controller's HTTP API.
The HTTP API provides a documentation via [[Swagger|http://swagger.io/]] and hence can be explored via the [[Swagger UI|HTTP API Discovery]]. This is a very convenient way to explore the back end's functionality. 

## How to get started?

Just go to [http://demo.dswarm.org](http://demo.dswarm.org) and try it out or setup your own local installation and run it from there.

### Installation and Configuration

It might be a good idea to run d:swarm locally to get full insight into the processes of our application.
Installation instructions can be found in the [[Developer Install]] guide, [[d:swarm Configuration|dswarm Configuration]] provides details on how to configure the system. (For productive use of d:swarm see [[Server Install]].)

### Running the System

Once installed, the BackOffice (usually) runs at `http://localhost:9999`.  You may want to have a look at the [[MySQL Cheat Sheet]] for our metadata repository schema (see also our [[domain model|Domain Model]]) and use a tool of your choice to explore the database.

## Contributing

You like to contribute? Awesome!

* [[Code Repository Structure]]
* [[Code Repository Handling]]
* [Issue Tracker](https://jira.slub-dresden.de) (register [here](https://jira.slub-dresden.de/secure/ContactAdministrators!default.jspa))
* [Mailing List](https://groups.google.com/forum/#!forum/dswarm)
* [@dswarm at Twitter](https://twitter.com/dswarm)
* [D:SWARM at Google+](https://plus.google.com/u/0/b/113858333420496787463/113858333420496787463/posts)
* [team contact](mailto:team@dswarm.org)

## License

All code from the repositories that belong to our project (see [[here|Code Repository Structure]]) is published under [APL2](http://www.apache.org/licenses/LICENSE-2.0) license (except of the [d:swarm Neo4j unmanaged extension](https://github.com/dswarm/dswarm-graph-neo4j), which is published under [GPL3](http://www.gnu.org/copyleft/gpl.html) license).
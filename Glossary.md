<!--- this index can be semi-automatically created by running github.com/seventwenty/dswarm-documentation/wiki/src-java/CreateIndexFromGlossary.java -->

* [[Attribute|Glossary#attribute]]
* [[Attribute Path|Glossary#attribute-path]]
* [[Back Office|Glossary#back-office]]
* [[Blank Node|Glossary#blank-node]]
* [[Class|Glossary#class]]
* [[Component|Glossary#component]]
* [[Configuration|Glossary#configuration]]
* [[Content Schema|Glossary#content-schema]]
* [[Data Hub|Glossary#data-hub]]
* [[Data Model|Glossary#data-model]]
* [[Data Perspective|Glossary#data-perspective]]
* [[Data Resource|Glossary#data-resource]]
* [[Data Resource Type|Glossary#data-resource-type]]
* [[Data Storage|Glossary#data-storage]]
* [[Data Type|Glossary#data-type]]
* [[DMP|Glossary#dmp]]
* [[Domain Model|Glossary#domain-model]]
* [[Draft (Mode)|Glossary#draft-(mode)]]
* [[Edge|Glossary#edge]]
* [[Entity|Glossary#entity]]
* [[Execution Environment|Glossary#execution-environment]]
* [[Filter|Glossary#filter]]
* [[Function|Glossary#function]]
* [[Graph|Glossary#graph]]
* [[Graph Data Model|Glossary#graph-data-model]]
* [[Job|Glossary#job]]
* [[Key Definition|Glossary#key-definition]]
* [[Literal|Glossary#literal]]
* [[Mapping|Glossary#mapping]]
* [[Mapping Input|Glossary#mapping-input]]
* [[Mapping Output|Glossary#mapping-output]]
* [[Metadata Repository|Glossary#metadata-repository]]
* [[Meta Data Model|Glossary#meta-data-model]]
* [[Modelling Perspective|Glossary#modelling-perspective]]
* [[Node|Glossary#node]]
* [[Perspectives|Glossary#perspectives]]
* [[Project|Glossary#project]]
* [[Property Graph|Glossary#property-graph]]
* [[Qualified Attribute|Glossary#qualified-attribute]]
* [[RDF|Glossary#rdf]]
* [[Record|Glossary#record]]
* [[Relationship|Glossary#relationship]]
* [[Schema|Glossary#schema]]
* [[Statement|Glossary#statement]]
* [[Task|Glossary#task]]
* [[Transformation|Glossary#transformation]]
* [[Transformation Engine|Glossary#transformation-engine]]
* [[URI|Glossary#uri]]
* [[Vocabulary|Glossary#vocabulary]]
* [[Widgets|Glossary#widgets]]

---

### Attribute

An attribute is a property or a type of a [[Relationship|Glossary#relationship]], e.g., “name”, “knows”. Attributes can be chained into an [[Attribute Path|Glossary#attribute-path]]. Attributes can be part of a [[Vocabulary|Glossary#vocabulary]] (or a [[Schema|Glossary#schema]] (via Attribute Paths)). In a simple (natural language) sentence ([[Statement|Glossary#statement]]) that consists of three parts (subject, predicate, object), e.g., “Walter knows Claire.”, attributes are predicates. In a [[Property Graph|Glossary#property-graph]] attributes are properties or [[Edges|Glossary#relationship]] of a [[Node|Glossary#node]].

* Hint: In non-hierarchical data structures like CSV files, the attribute corresponds to the attribute path
* alternative names: property, relationship type, edge type, edge label, predicate

### Attribute Path

An attribute path is an identifier or way to a certain element(s) or value(s) (e.g. [[Literals|Glossary#literal]]) of a [[Record|Glossary#record]] in a [[Data Model|Glossary#data-mpdel]]. Attribute paths are an ordered lists of [[Attribute|Glossary#attribute]]s. A bunch of attribute paths can be composed to a [[Schema|Glossary#schema]]. A [[Mapping|Glossary#mapping]] can refer to certain attribute paths.

* This might be a column header in a CSV file or a certain node in a nested XML structure
* Examples: _/dc:creator/foaf:family_name_ (to address attributes in an RDF graph), _/autor/name_ (to address attributes in an XML file) or _/name_ (to address “flat” attributes – the column headers – in a CSV file)
* Note: attribute paths are not always a unique identifier or way to certain element(s) or value(s); sometimes more complex [[Filters|Glossary#filter]] are necessary to address element(s) or value(s) uniquely (or more precise).
* alternative names: property path

### Blank Node

A blank node or bnode is an anonymous resource that belongs to another resource and has no own identifier, e.g., a MABXML ‘Datensatz’ consists of parts that are called ‘Feld’ – those parts can be represented as blank nodes. Blank nodes can be part of [[Statements|Glossary#statement]] within [[Records|Glossary#record]].

### Back Office

The web-based UI of the [[DMP|Glossary#dmp]] is called back office. It is intended for knowledge workers, e.g., system librarians, that have knowledge of the data formats and business logics, which needs to be applied to transform data from one format into another. Amongst others, currently the [[Data Perspective|Glossary#data-perspective]] and [[Modelling Perspective|Glossary#modelling-perspective]] are part of this UI. See [http://demo.dswarm.org](http://demo.dswarm.org) for a testing version.

### Class

A class is a type or universal to specify or categorize a concrete object or particular, e.g., a [[Record|Glossary#record]] class (as part of a [[Schema|Glossary#schema]]) can be book or document. Classes can be part of a [[Vocabulary|Glossary#vocabulary]].

* see also: [universal @ Wikipedia](http://en.wikipedia.org/wiki/Universal_%28metaphysics%29) and [particular @ Wikipedia](http://en.wikipedia.org/wiki/Particular)

### Component

A component is a mechanism to describe the instantiation/utilisation of a [[Function|Glossary#function]] or [[Transformation|Glossary#transformation]], i.e., a mapping of variables or static values to the parameters of the utilised function or transformation. A component can be part of a Transformation or [[Mapping|Glossary#mapping]] that make use of existing functions or transformation in a concrete context.

### Configuration

A configuration is a bunch of settings or parameters that are necessary to interpret the data of a [[Data Resource|Glossary#data-resource]]. A CSV file, for example, can be parsed by a given column delimiter, row delimiter, the encoding of the content, etc.. Those settings are required to interpret the dumb plain data into useful bits of information. The result of the application of a configuration to a data resource is a [[Data Model|Glossary#data-model]].

### Content Schema

A content schema is a schema that builds on top of a structure schema ([[meta data model|Glossary#meta-data-model]]), e.g., '[MABxml](http://www.dnb.de/DE/Standardisierung/Formate/MABxml/mabxml_node.html)' is a structure [[Schema|Glossary#schema]] for '[MAB](http://de.wikipedia.org/wiki/Maschinelles_Austauschformat_f%C3%BCr_Bibliotheken)', which is a content schema. Usually content schemata follow a key/value structure. That's why, a content schema refers to a (possible) ordered list of [[Attribute Paths|Glossary#attribute-path]] that hold the parts of the key, i.e., their values form the key, e.g., in MABxml these are 'nr' and 'ind'. Concrete instances of those key/value pair are called [[Key Definitions|Glossary#key-definition]]. Furthermore, a content schema knows the attribute path where the values can be found re. the structure schema, e.g., in MABxml this 'feld > value'. Finally, a content schema can hold further details, e.g., the attribute path that directs to a legacy record identifier.

### Data Hub

Data hub is the central [[Data Storage|Glossary#data-storage]] for content within the [[DMP|Glossary#dmp]]. It is storing all available/registered data, i.e., all (normalized) content ([[Records|Glossary#record]]) from [[Data Resources|Glossary#data-resource]] (represented/partitioned as [[Data Models|Glossary#data-model). Currently, all data is represented in a [[Graph|Glossary#graph]]. Data models can be viewed as sub graphs.

* hint: The data describing the processing workflows is stored in the [[Metadata Repository|Glossary#metadata-repository]]
* alternative name: internal data storage

### Data Model

A data model is an interpretation of a [[Data Resource|Glossary#data-resource]] through a [[Configuration|Glossary#configuration]] (e.g. a csv file can be parsed by a given column delimiter, row delimiter, the encoding of the content, etc.). A data model consists of a bunch of [[Records|Glossary#record]]. Each input data resource is processed/loaded via a configuration into the [[Data Hub|Glossary#data-hub]] of the Data Management Platform. The result is a data model that refers to its data resource, configuration and [[Schema|Glossary#schema]] of the data (records).

* note: data model is sometimes utilised as replacement for [[Meta Data Model|Glossary#meta-data-model]] (which has a different meaning)

### Data Perspective

In the web-based UI ([[Back Office|Glossary#back-office]]) the data [[Perspective|Glossary#perspective]] enables the user to perform all data uploads ([[Data Resource|Glossary#data-resource]] creation/insert) and [[Configurations|Glossary#configuration]] etc. in order to produce the correct [[Data Model|Glossary#data-model]] which can be used for modelling purposes (i.e. via a [[Project|Glossary#project]]).

* alternative name: data view

### Data Resource

A data resource refers to or denotes the actual data (“bits and bytes”) that is contained in a source or a target without any interpretation. A data resource (the data of a data resource) can be interpreted by a [[Configuration|Glossary#configuration]]. The result of this interpretation/processing is a [[Data Model|Glossary#data-model]] consisting of [[Records|Glossary#record]]. A data resource can have a certain [[type|Glossary#data-resource-type]].

* alternative names : raw data, data source (for input data resource), resource, data
* note: a data resource can be on both ends, i.e., there are input data resources and output data resource

### Data Resource Type

A [[data resource|Glossary#data-resource]] type refers to or denotes a certain type of data source system (eg. csv, xml, mysql, ...). It can be compared to media type/content type (see [Internet media type @ Wikipedia](http://en.wikipedia.org/wiki/Internet_media_type) or [RFC 2046: MIME type](http://tools.ietf.org/html/rfc2046)), e.g., _text/xml_ (as example for a generic media type) or _application/vnd.openxmlformats-officedocument.presentationml.presentation_ (as example for a rather specific media type (on top of a more generic type)).

### Data Storage

A data storage is a system for storing and maintaining data. It can be, e.g., a file system or database. Currently, the [[DMP|Glossary#dmp]] consists of two data storages. One for storing all processing metadata - the [[Metadata Repository|Glossary#metadata-repository]] - and another one for storing all content (data) - the [[Data Hub|Glossary#data-hub]].

### Data Type

A data type specifies the value type of a [[Literal|Glossary#literal]] (a simple value of an [[Attribute|Glossary#attribute]]/[[Attribute Path|Glossary#attribute-path]]), e.g., _xsd:string_, _xsd:dateTime_.

### DMP

Acronym for Data Management Plattfrom. Also know as d:swarm.

### Domain Model

An application or data has a domain model that describes all entities and relationships of this application or data. In a data processing tool (e.g. d:swarm) the domain model of the __application__ is not the domain model of the __data__ that can be processed with this application, i.e., the domain model of the application is on another higher (meta) level. d:swarm, for example, is designed for primarily working with bibliographic [[Records|Glossary#record]], i.e., the __data__ domain model is library (with [[Entities|Glossary#entity]] such as resource (document, book), person (author, contributor), etc. (stored in the [[Data Hub|Glossary#data-hub]])); however, the __application__ domain model of the [[DMP|Glossary#dmp]] is data processing (with entities such as [[Mapping|Glossary#mapping]], [[Job|Glossary#job]], [[Attribute Path|Glossary#attribute-path]] (stored in the [[Metadata Repository|Glossary#metadata-repository]])).

* see: [domain model (@ Wikipedia)](http://en.wikipedia.org/wiki/Domain_model), [domain-driven design (@ Wikipedia)](http://en.wikipedia.org/wiki/Domain-driven_design)

### Draft (Mode)

While creating, updating, deleting mappings, filter or transformations in the [[Modelling Perspective|Glossary#modelling-perspective]] and not yet saving the work, it is locally stored in the browser.

### Edge

See [[Relationship|Glossary#relationship]].

### Entity

An entity is the hypernym for describing all terms, parts, classes or types of a [[Domain Model|Glossary#domain-model]]. In our __application__ domain model, these are for example [[Attribute Path|Glossary#attribute-path]]s, [[Mappings|Glossary#mapping]], [[Transformations|Glossary#transformation]]. They are stored in the [[Metadata Repository|Glossary#metadata-repository]].

* alternative name: resource

### Execution Environment

The execution environment is an application where [[Tasks|Glossary#task]] can be executed, i.e., where the modelled business logics are applied on (ingested) data (input [[Data Model|Glossary#data-model]]) and the result (output data model) is generated (and (optionally) the [[Data Hub|Glossary#data-hub]] is updated).

* alternative names : runtime environment, execution engine, execution system, runtime architecture

### Filter

A business logic (e.g., graph pattern, e.g., a Cypher query) that reduces or specifies the data that should be addressed/processed via a [[Mapping|Glossary#mapping]]. Filters can be defined on both endings of a mapping, i.e., there can be input filters (in [[Mapping Inputs|Glossary#mapping-input]]) and output filters (in [[Mapping Outputs|Glossary#mapping-output]]).

### Function

A function is a data processing method or operation. It consists of a bunch of (input) parameters, an output (parameter) and a certain transformation logic that will be applied to the data in a data stream of a data processing workflow ([[Job|Glossary#job]]). A simple function is a kind of atomic operation. Extended or composed functions are [[Transformations|Glossary#transformation]]. Functions (or transformations) can be (re-)utilised in transformations or [[Mappings|Glossary#mapping]] (via [[Components|Glossary#component]]).

* Example : A replacement function replaces a certain value _\<a\>_ with a defined value _\<b\>_.

### Graph

The data of the [[Data Models|Glossary#data-model]] of d:swarm is stored in a graph (the [[Data Hub|Glossary#data-hub]]). Currently, this graph relies on a [[Property Graph|Glossary#property-graph]]-based representation.

### Graph Data Model

A graph data model is a data model or [[Meta Data Model|Glossary#meta-data-model]] to describe the knowledge representation structure in a [[Graph|Glossary#graph]]. An example of an abstract graph data model is the [[Property Graph|Glossary#property-graph]]. (Graph) data models can be layered, e.g., the property graph data model can act as a meta data model for another data model, e.g., [[RDF|Glossary#rdf]] (which is the case for the [Graph Data Model](https://github.com/dswarm/dswarm-documentation/wiki/Graph-Data-Model) applied in the [[Data Hub|Glossary#data-hub]] of d:swarm).

### Job

A job is a collection of [[Mappings|Glossary#mapping]] that can be executed with an input [[Data Model|Glossary#data-model]] that contains data ([[Records|Glossary#record]]) that make use of the utilised input [[Attribute Path|Glossary#attribute-path]]s of the mappings. Mappings from a job are independent from an input data model and an output data model. A job can be configured to a concrete [[Task|Glossary#task]] with an input data model and an output data model, i.e., a job can be instantiated/utilised by a bunch of tasks.

* alternative names: data processing workflow, data transformation workflow
* note: job is also used in more abstract descriptions (context), where a job refers to both the job and the task(s) that utilise the job

### Key Definition

A key definition is a specific [[Filter|Glossary#filter]] that can be offered and utilised, when a [[Schema|Glossary#schema]] contains a [[Content Schema|Glossary#content-schema]]. This filter refers then to a certain key in a content schema, e.g., "102b" in the [MAB](http://www.dnb.de/DE/Standardisierung/Formate/MAB/mab_node.html) format.

### Literal

A literal represents a value of an [[Attribute|Glossary#attribute]] within a [[Statement|Glossary#statement]] in a [[Record|Glossary#record]], e.g., in “The book has been published in 2011″ the value of the attribute ‘published (in)’ is ’2011′. A value can have a [[Data Type|Glossary#data-type]], e.g., string or integer.

### Mapping

A mapping encapsulates a [[Function|Glossary#function]] (or [[Transformation|Glossary#transformation]]). It can refer to __multiple__ [[Mapping Inputs|Glossary#mapping-input]] and __one__ [[Mapping Output|Glossary#mapping-output]]. The mapping inputs are mapped to the parameters of the function and the mapping output is mapped to the output of the function. The instantiation/utilisation of transformations by mappings is realized in the same way transformations utilise (other) functions - by means of [[Components|Glossary#component]]: Each mapping can have a (transformation) component that describes the parameter mappings and refers to the utilised function.

### Mapping Input

A Mapping Input is an [[Attribute Path|Glossary#attribute-path]] applied in a concrete [[Mapping|Glossary#mapping]] on the input [[Data Model|Glossary#data-model]]. A mapping input can consist of a (optional) [[Filter|Glossary#filter]] to reduce the amount of data for a certain attribute path.

### Mapping Output

A Mapping Output is an [[Attribute Path|Glossary#attribute-path]] applied in a concrete [[Mapping|Glossary#mapping]] on the output [[Data Model|Glossary#data-model]]. A mapping output can consist of a (optional) [[Filter|Glossary#filter]] to reduce the amount of data for a certain attribute path.

### Metadata Repository

A [[Data Storage|Glossary#data-storage]] that contains all available metadata for describing the data processing logic etc. (__application__ domain model; via (inter-connected) [[Entities|Glossary#entity]], e.g. [[Schema|Glossary#schema]], [[Task|Glossary#task]] or [[Data Model|Glossary#data-model]]) utilised in d:swarm.

### Meta Data Model

A meta data model or simply data model is a knowledge representation structure to describe something, e.g., [[graphs|Glossary#graph]]. Examples of meta data models are [[Property Graph|Glossary#property-graph]] or [[RDF|Glossary#rdf]].

### Modelling Perspective

The modelling [[Perspective|Glossary#perspective]] is the central working space for knowledge workers that would like to work with  the [[DMP|Glossary#dmp]], e.g., for designing, testing and debugging transformation logics (creating and maintain [[Projects|Glossary#project]]). It is part of the [[Back Office|Glossary#back-office]] application of d:swarm.

### Node

A node or vertex is a fundamental part in a [[Graph Data Model|Glossary#graph-data-model]] (e.g. [[Property Graph|Glossary#property-graph]]) of a graph database. A node can have attributes (key-value pairs), i.e., properties. A node can have labels or types to categorise the node. 

### Perspectives

Perspectives are individual sites in the web-based UI ([[Back Office|Glossary#back-office]]), which serve a certain scope.
* Examples for perspectives are [[Data Perspective|Glossary#data-perspective]], Administration Perspective and [[Modelling Perspective|Glossary#modelling-perspective]]
* alternative name : view

### Project

A project refers to all related parts that are relevant to design a whole [[data processing workflow|Glossary#job]], i.e., especially an (sample) input [[Data Model|Glossary#data-model]], a bunch of [[Mappings|Glossary#mapping]] (that can selectively be exported as a [[Job|Glossary#job]]) and optionally self-defined [[Functions|Glossary#function]] (or [[Transformations|Glossary#transformation]]).

### Property Graph

A Property Graph is a [[Graph Data Model|Glossary#graph-data-model]] that consists of [[Nodes|Glossary#node]] and [[Relationships|Glossary#relationship]]. Whereby, the relationships are directed and binary, i.e., each relationship has always one source and one target node. A Property Graph represents/is a [[Graph|Glossary#graph]]. Currently, the [Graph Data Model](https://github.com/dswarm/dswarm-documentation/wiki/Graph-Data-Model) utilised for the [[Data Hub|Glossary#data-hub]] in d:swarm makes use of a Property Graph.

### Qualified Attribute

Qualified [[Attributes|Glossary#attribute]] are properties that describe a [[Statement|Glossary#statement]] more in detail, i.e., they qualify or contextualize the statement, e.g.,  provenance, version, evidence or weighting.
 
### RDF

The resource description framework is a [[(meta) data model|Glossary#meta-data-model]] that consists of [[Statements|Glossary#statement]] that are simple sentences of the structure: subject, predicate, object. Whereby, subjects can be resources (cf. [[Records|Glossary#record]]) with a [[URI|Glossary#uri]] as identifier or [[Blank Nodes|Glossary#blank-node]]. Predicates ([[Attributes|Glossary#attribute]]) are usually represented by a URI as well. Objects can be a resource with a URI, a blank node or a [[Literal|Glossary#literal]]. Currently, the [Graph Data Model](https://github.com/dswarm/dswarm-documentation/wiki/Graph-Data-Model) utilised for the [[Data Hub|Glossary#data-hub]] in d:swarm makes use of RDF on top of a [[Property Graph|Glossary#property-graph]].

A similar (meta) data model is EAV (entity-attribute-value).

* See also [entity-attribute-value model @ Wikipedia](http://en.wikipedia.org/wiki/Entity-attribute-value_model)

### Record

A record is a resource description or object (cf. [[Entity|Glossary#entity]]) that describes a certain thing, e.g., a book. A book, for example, has an author, a publishing date, a publisher, etc. Records are the main unit of work of the Data Management Platform. A [[Data Model|Glossary#data-model]] (within the [[Data Hub|Glossary#data-hub]]) consists of a bunch of records (of certain record [[Classes|Glossary#class]]). Whereby, a single record consists of a bunch of [[Statements|Glossary#statement]]. Records can follow a certain [[Schema|Glossary#schema]].

alternative names : bibliographic record, Datensatz
see : Bibliographic Record @ Wikipedia

### Relationship

A relationship or [[Edge|Glossary#edge]] is a fundamental part in a [[Graph Data Model|Glossary#graph-data-model]] of a graph database. A relationship can connect two or more [[Nodes|Glossary#node]] to each other. A relationship can be directed or undirected. A relationship can have a type or label to categorise it. A relationship can have properties to qualify it. A directed, binary relationship (incl. its start and end node) can also be viewed as simple subject-predicate-object [[Statement|Glossary#statement]] (Node-Edge-Node).

### Schema

A schema is a collection of [[Attribute Path|Glossary#attribute-path]]s, a (generic) [[Class|Glossary#class]] for [[Records|Glossary#record]] and (optionally) a [[Content Schema|Glossary#content-schema]]. Each [[Data Model|Glossary#data-model]] refers to a schema. All pieces of information in a data model should be addressable via the attribute paths of its schema. The schema of a CSV file ([[Data Resource|Glossary#data-resource]]), for example, consists of the names (or positions) of the headers, i.e., each header is an [[Attribute|Glossary#attribute]] (thereby, the Attribute Paths are equal to those attributes, since CSV files have a flat hierarchy). A schema can refer to certain sub-schemata or make use of other existing schemas to describe records (resources) at specific attribute paths, .e.g., a _dcterms:creator_ attribute (path) can refer to a specific schema for describing persons etc. Hence, a schema can be a composition of schemata.

### Statement

A statement – a simple sentence with the structure: subject, predicate, object – is the fundamental knowledge representation structure of the [Graph Data Model](https://github.com/dswarm/dswarm-documentation/wiki/Graph-Data-Model) in our [[Data Hub|Glossary#data-hub]]. Whereby, each subject and object is represented by a [[Node|Glossary#node]] and the predicate is always a [[Relationship|Glossary#relationship]] ([[Edge|Glossary#edge]]). Hence, a statement made of subject, predicate, object is represented by a node-edge-node structure. The option of properties at relationships enables the ability to add fine-grained (external) context information ([[Qualified Attributes|Glossary#qualified-attribute]]), e.g., provenance, version or evidence, at the level of statements or to qualify a statement more precise, e.g., weighting etc. A [[Record|Glossary#record]] consists of a bunch of statements.

### Task

A task is a concrete execution unit of a [[Job|Glossary#job]], i.e., besides the [[Mappings|Glossary#mapping]] from a job, a task defines an input [[Data Model|Glossary#data-model]] and an output data model on which the job can be executed, i.e., it refers to the concrete data source and target of the [[data processing workflow|Glossary#job]]. A task is the central data processing unit in d:swarm.

### Transformation

A transformation is an extended [[Function|Glossary#function]], i.e., it is a composition of existing functions or transformations that are utilised/instantiated by [[Components|Glossary#component]] of the transformation. The data processing workflow of a transformation is the ordered list or sequence of its components, i.e., components can be connected to each other and describe thereby the processing pipeline of the workflow. The detailed workflow of a transformation can be viewed and manipulated in the [[transformation logic widget|Glossary#widgets]]. Transformations or functions can be instantiated/utilised by a [[Mapping|Glossary#mapping]], i.e., the (transformation) component of the mapping instantiates a transformation or functions by its parameter mapping.

* alternative names: -transformation process, transformation pipeline, transformation logic-
* note: transformation is also used in more abstract descriptions (context), where transformation refers to the transformation pipeline or logic of a mapping

### Transformation Engine

The part of the data management application that executes the [[Tasks|Glossary#task]]. See also [[Execution Environment|Glossary#execution-environment]].

### URI

A URI is a uniform resource identifier for denoting something, e.g., resources (cf. [[Records|Glossary#record]]), properties (cf. [[Attributes|Glossary#attribute]]) or resource types (cf. [[Classes|Glossary#class]]).

See also [URI @ Wikipedia](http://en.wikipedia.org/wiki/URI)

### Vocabulary

A vocabulary or ontology is a set of terms (universals). Terms can be [[Attribute|Glossary#attribute]]s (properties) or [[Classes|Glossary#class]] (types).

### Widgets

Every box in the [[Modelling Perspective|Glossary#modelling-perspective]] in the web-based UI ([[Back Office|Glossary#back-office]]) is called a widget. The following widgets are available:
* Source Data Widget
* Mapping Area
* Target Data Widget
* Configuration Widget
* Transformation Logic Widget
* Function List Widget
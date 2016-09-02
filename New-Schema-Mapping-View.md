## Goals

* reduce the amount of information to an absolute minimum, i.e., only display elements that are really necessary to grasp and edit a particular task (e.g. create a mapping from a certain attribute path)
* it must be possible to check schema coverage
* search and filters need to be applicable to schemata and mappings

## General Approach

[![new schema mapping view - general approach](https://avgl.mybalsamiq.com/mockups/4924905.png?key=db43ddb9b5ac685515f635be160eb4105e1f0e38)](https://avgl.mybalsamiq.com/mockups/4924905.png?key=db43ddb9b5ac685515f635be160eb4105e1f0e38 "New Schema Mapping View - General Approach")

* when creating a mapping you can still draw arrows from the input schema to the output schema
* only max. 10 mappings should be visible
* the part in the middle should be in an own widget (+ scrollable (analogues to the schema widgets))
* if one selects an attribute path in the input schema or output schema, then only those mappings are displayed that make use of this attribute path (or sub paths, if the path is in an higher leval and sub paths exist)
* search and filters should be applicable to mappings (don't display to much information at once!)
* don't display to many arrows at once (this is only confusing)
* input and output attribute paths of the mappings should be marked (to illustrate schema coverage)
* the mapping list in the middle can probably be more present so that only relevant parts of schemata are displayed, when a mapping is selected

### Functionality

#### Variants

* if you select an input attribute path, then only those mappings are displayed that make use of this attribute path (incl. arrows to the output attribute paths)
* if you select an output attribute path, then only those mapping are displayed that make use of this attribute path (incl. arrows from the input attribute paths)
* if you select a particular mapping, then arrows will be displayed to the utilised input and output attribute paths
* arrows of all visible mappings (**max. 10**) can be displayed as well

#### Search & Filters

* search can be applied to
  * the input schema
  * the mappings
  * the output schema

##### Filter Capabilities (Examples)

* show all input attribute paths, where a mapping starts from (input schema filter)
* show all output attribute paths, where a mapping directs to (output schema filter)
* show all output attribute paths, where **no** mapping directs to (output schema filter)
* show all input attribute paths, where **no** mapping starts from (input schema filter)

## Attribute Path Selection + Visibility

### 1st Variant (Basic Behaviour)

[![new schema mapping view - attribute path selection - 1st variant](https://avgl.mybalsamiq.com/mockups/4924962.png?key=43adfb0837fb5f8ddf146faf3e60c6a18b49f2eb)](https://avgl.mybalsamiq.com/mockups/4924962.png?key=43adfb0837fb5f8ddf146faf3e60c6a18b49f2eb "New Schema Mapping View - Attribute Path Selection - 1st Variant")

* if an input or output attribute path is selected, then only those mappings will be displayed that make use of them (or their sub paths, if the attribute path is part of a higher level and sub paths exist)
* the input attribute path srecord > metadata > mrecord > datafield > subfield > value is selected

### 2nd Variant (Alternative)

[![new schema mapping view - attribute path selection - 2nd variant](https://avgl.mybalsamiq.com/mockups/4924977.png?key=8293a3f71e0cd127f2f68b7cf821a016a0408cea)](https://avgl.mybalsamiq.com/mockups/4924977.png?key=8293a3f71e0cd127f2f68b7cf821a016a0408cea "New Schema Mapping View - Attribute Path Selection - 2nd Variant")

* if a mapping is selected, then only those attribute paths are displayed that are utilised by this mapping
* input attribute path srecord > header > identifer is selected
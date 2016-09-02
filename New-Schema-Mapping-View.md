# Goals

* reduce the amount of information to an absolute minimum, i.e., only display elements that are really necessary to grasp and edit a particular task (e.g. create a mapping from a certain attribute path)
* it must be possible to check schema coverage
* search and filters need to be applicable to schemata and mappings

# General Approach

[![new schema mapping view # general approach](https://avgl.mybalsamiq.com/mockups/4924905.png?key=db43ddb9b5ac685515f635be160eb4105e1f0e38)](https://avgl.mybalsamiq.com/mockups/4924905.png?key=db43ddb9b5ac685515f635be160eb4105e1f0e38 "New Schema Mapping View - General Approach")

* when creating a mapping you can still draw arrows from the input schema to the output schema
* only max. 10 mappings should be visible
* the part in the middle should be in an own widget (+ scrollable (analogues to the schema widgets))
* if one selects an attribute path in the input schema or output schema, then only those mappings are displayed that make use of this attribute path (or sub paths, if the path is in an higher leval and sub paths exist)
* search and filters should be applicable to mappings (don't display to much information at once!)
* don't display to many arrows at once (this is only confusing)
* input and output attribute paths of the mappings should be marked (to illustrate schema coverage)
* the mapping list in the middle can probably be more present so that only relevant parts of schemata are displayed, when a mapping is selected 
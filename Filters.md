# Filters

Currently, a [[Filter|Glossary#filter]] can be defined at [[Job|Glossary#job]] level (as skip filter) or per [[Mapping Input|Glossary#mapping-input]] at a [[Mapping|Glossary#mapping]]. Each filter expression at a certain [[Attribute Path|Glossary#attribute-path]] can be of a certain type, e.g., a regular expression or numeric filter.

## Filter Expression Types

Currently, 4 filter expression types are available (i.e. the method how the filter expression (string) should be interpreted at processing time).

### Regular Expressions

The filter expression should be a valid [regular expression](https://wikipedia.org/wiki/Regular_expression), i.e. following the regular expression syntax of Java 8 (see [here](http://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html)).

### Numeric Filters

A Numeric must consist of a quantifier and a number. Following quantifiers are possible:

* ___<___ smaller than: the value x must be smaller than the value y, e.g. "< 5"
* ___>___ greater than: the value x must be greater than the value y, e.g. "> 1"
* ___==___ equals: the value x must be equal to the value y, e.g. "== 3"
* ___<=___ smaller than or equals: the value x must be smaller than or equals to the value y, e.g. "<= 2"
* ___>=___ greater than or equals: the value x must be greater than or equals to the value y, e.g. ">= 0"

### Equals

The value must exactly match the filter expression.

### Not-Equals

The value cannot match the filter expression at all.
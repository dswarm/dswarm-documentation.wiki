__Note:__ d:swarm uses functions of the Metafacture framework for data transformation. You can find more detailed information about these functions at https://github.com/culturegraph/metafacture-core/wiki/Metamorph-functions and https://github.com/metafacture/metafacture-core/wiki/Metamorph-collectors.

<table>
  <thead>
    <tr>
      <th>Function</th>
      <th>Description</th>
      <th>Parameter</th>
      <th>Explanation</th>
      <th>Example</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3">case</td>
      <td rowspan="3">Letter characters are transformed to lower or
      upper case.</td>
      <td>language</td>
      <td>
        <a class="external-link"
        href="http://docs.oracle.com/javase/8/docs/api/java/util/Locale.html"
        rel="nofollow">locale</a>
      </td>
      <td>en (for English)</td>
    </tr>
    <tr>
      <td>upper</td>
      <td>lower case is converted to upper case</td>
      <td>SLUB DRESDEN</td>
    </tr>
    <tr>
      <td>lower</td>
      <td>upper case is converted to lower case</td>
      <td>slub desden</td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">compose</td>
      <td rowspan="2">Wraps the value in a prefix and postfix.
      Prefixing a mapping value “swarm” with “d:” will result in
      “d:swarm”.</td>
      <td>prefix</td>
      <td>prefix string</td>
      <td>d:</td>
    </tr>
    <tr>
      <td>postfix</td>
      <td>postfix string</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="3">concat</td>
      <td rowspan="3">
        <p>Combines the values of several attributes into one
        element, adding option prefix and postfix strings, and
        passes result to output.</p>
        <p>Value 1: “SLUB”</p>
        <p>Value 2: “Dresden”</p>
        <p>delimiter: “-”</p>
        <p>prefix: “Pre”</p>
        <p>postfix: “Post”</p>
        <p>Result: “PreSLUB-DresdenPost”</p>
      </td>
      <td>delimiter</td>
      <td>delimiter used to separate concatenated values</td>
      <td></td>
    </tr>
    <tr>
      <td>prefix</td>
      <td>prefix string</td>
      <td></td>
    </tr>
    <tr>
      <td>postfix</td>
      <td>postfix string</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>constant</td>
      <td>Replaces the value with a constant string.</td>
      <td>value</td>
      <td>replace value</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>count</td>
      <td>Counts occurrences of an attribute and passes result to
      output.</td>
      <td>no parameter</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>equals</td>
      <td>Filtering based on equality of the inpupt attribute and
      the function parameter. If the same, the input attribute is
      passed to output.</td>
      <td>string</td>
      <td>comparison value</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="3">htmlanchor</td>
      <td rowspan="3">Creates an HTML anchor tag with the following
      pattern (without "+" and spaces): 
      <p>&lt;a href=" + prefix + value + postfix +
      "&gt;title&lt;/a&gt;</p>
      <p>Example to be mapped: "slub-dresden"
      <br />Result: &lt;a
      href="http://www.slub-dresden.de/"&gt;Homepage SLUB
      Dresden&lt;/a&gt;</p></td>
      <td>prefix</td>
      <td>prefix string</td>
      <td>http://www.</td>
    </tr>
    <tr>
      <td>postfix</td>
      <td>postfix string</td>
      <td>.de</td>
    </tr>
    <tr>
      <td>title</td>
      <td>link text</td>
      <td>Homepage SLUB Dresden</td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="4">isbn</td>
      <td rowspan="4">ISBN cleaning, checkdigit verication and
      transformation between ISBN 10 and ISBN 13. Non-digit
      characters can be eliminated. ISBN can be validated.</td>
      <td>isbn13</td>
      <td>transformation to ISBN 13</td>
      <td></td>
    </tr>
    <tr>
      <td>isbn10</td>
      <td>transformation to ISBN 10</td>
      <td></td>
    </tr>
    <tr>
      <td>clean</td>
      <td>elimination of non-digit characters</td>
      <td></td>
    </tr>
    <tr>
      <td>verifyCheckDigit</td>
      <td>validation</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>normalize-utf8</td>
      <td>UTF-8 normalization. Transforms umlauts into canonical
      form.</td>
      <td>no parameter</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>not-equals</td>
      <td>Filtering based on inequality. If unequal, attribute
      value is passed to putput.</td>
      <td>string</td>
      <td>comparison value</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">occurence</td>
      <td rowspan="2">
        <p>Filtering based on occurrence.</p>
        <p>Values to be mapped (e.g. result of split): “SLUB”
        “Dresden” “d:swarm” “DMP”</p>
        <p>only: “moreThen 2″</p>
        <p>sameEntity: “True”</p>
        <p>Result: “d:swarm” “DMP”</p>
      </td>
      <td>only</td>
      <td>Position of element</td>
      <td>
        <p>moreThen 2</p>
        <p>3</p>
        <p>lessThen</p>
      </td>
    </tr>
    <tr>
      <td>sameEntity</td>
      <td></td>
      <td>
        <p>True</p>
        <p>False</p>
      </td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">regexp</td>
      <td rowspan="2">Regexp matching returning the first
      occurrence of a pattern. The pattern is a Java regex
      pattern.</td>
      <td>format</td>
      <td>order of the capturing groups</td>
      <td>${1}</td>
    </tr>
    <tr>
      <td>match</td>
      <td>regex pattern</td>
      <td>^isbn\d\d\-(\d{10,13})</td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">replace</td>
      <td rowspan="2">Replaces a pattern with a string. The pattern
      is a Java regex pattern.</td>
      <td>pattern</td>
      <td>regex pattern</td>
      <td>^isbn\d\d\-(\d{10,13})</td>
    </tr>
    <tr>
      <td>with</td>
      <td>replace value</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>split</td>
      <td>
        <p>Splitting based on a regexp.</p>
        <p>Value to be split: “SLUB-Dresden”</p>
        <p>delimiter: “-”</p>
        <p>Result: “SLUB” and “Dresden” are passed to output</p>
      </td>
      <td>delimiter</td>
      <td>regex pattern</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">substring</td>
      <td rowspan="2">
        <p>Extracts a substring.</p>
        <p>value: “SLUB Dresden” start=0, end=7, returns “SLUB
        Dr”</p>
      </td>
      <td>end</td>
      <td>index position of the last character</td>
      <td></td>
    </tr>
    <tr>
      <td>start</td>
      <td>index position of the first characte</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>trim</td>
      <td>Trims all white spaces at the beginning and at the end of
      the attribute value.</td>
      <td>no parameter</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>urlencode</td>
      <td>Transforms all characters not allowed in a URL into
      URL-compatible characters.</td>
      <td>no parameter</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">regexlookup</td>
      <td rowspan="2">Performs a table lookup where keys may be
      regexes.</td>
      <td>lookupString</td>
      <td>A map or uploaded file that contains key/value
      pairs.</td>
      <td></td>
    </tr>
    <tr>
      <td>default</td>
      <td>Value used if no corresponding key is found.</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="3">dewey</td>
      <td rowspan="3">Dewey conversion and verification.</td>
      <td>precision</td>
      <td>A decimal number (represented in string format) showing
      the desired precision of the returned number; i.e. 100 to
      round to nearest hundred, 10 to round to nearest ten, 0.1 to
      round to nearest tenth, etc.</td>
      <td></td>
    </tr>
    <tr>
      <td>addLeadingZeros</td>
      <td>Add leading zeros to a Dewey number (if not
      present).</td>
      <td></td>
    </tr>
    <tr>
      <td>errorString</td>
      <td>Error string that should be written as value, if the
      input string is not a valid Dewey number.</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">http-api-request</td>
      <td rowspan="2">HTTP API GET request with the input value as
      URI. Note: the URI should probably composed in a previous
      component, i.e., the http-api-request function expects a
      valid URI. Note: the response needs to be processed in a
      further component, e.g.,parse-json.</td>
      <td>acceptType</td>
      <td>The accept type of the HTTP API request.</td>
      <td></td>
    </tr>
    <tr>
      <td>errorString</td>
      <td>Error string that should be written as value, if the HTTP
      API request fails for some reason.</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">parse-json</td>
      <td rowspan="2">Parses the input value with help of the given
      JSONPath.</td>
      <td>jsonPath</td>
      <td>The JSONPath to extract values from the given input JSON
      value. Note: the JSONPath must conform 
      <a href="http://goessner.net/articles/JsonPath/">
      http://goessner.net/articles/JsonPath/</a>.</td>
      <td></td>
    </tr>
    <tr>
      <td>errorString</td>
      <td>Error string that should be written as value, if the JSON
      parsing fails for some reason.</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="3">collect</td>
      <td rowspan="3">Collects all received values and concatenates
      them on record end. Useful for values of a field that occurs
      multiple times in a record.</td>
      <td>delimiter</td>
      <td>delimiter used to separate concatenated values</td>
      <td></td>
    </tr>
    <tr>
      <td>prefix</td>
      <td>prefix string</td>
      <td></td>
    </tr>
    <tr>
      <td>postfix</td>
      <td>postfix string</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="3">multi-collect</td>
      <td rowspan="3">Collects all received values and concatenates them on record end.</td>
      <td>delimiter</td>
      <td>delimiter used to separate concatenated values</td>
      <td></td>
    </tr>
    <tr>
      <td>prefix</td>
      <td>prefix string</td>
      <td></td>
    </tr>
    <tr>
      <td>postfix</td>
      <td>postfix string</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>numfilter</td>
      <td>Extract data based on matching a numeric filter. Syntax
      is "&gt;" for greater then, "&lt;" for less then, "==" for
      equals, "&gt;=" for greater then or equals and "&lt;=" for
      less then or equals. Note: all '&lt;' and '&gt;' signs should
      be encoded in attributes, like '&amp;lt;' and
      '&amp;gt;'.</td>
      <td>expression</td>
      <td>numeric filter expression</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="3">issn</td>
      <td rowspan="3">ISSN conversion and verification.</td>
      <td>format</td>
      <td>Formats/normalizes the given ISSN with a hyphen after the
      4th digit (+ upper-cases the last character)</td>
      <td></td>
    </tr>
    <tr>
      <td>check</td>
      <td>Check the given ISSN with help of the checksum character
      at the end of the ISSN (default = true)</td>
      <td></td>
    </tr>
    <tr>
      <td>errorString</td>
      <td>Error string that should be written as value, if the
      input string is not a valid ISSN</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">convert-value</td>
      <td rowspan="2">Convert a value to a certain value type,
      e.g., RESOURCE, LITERAL or BNODE.</td>
      <td>format</td>
      <td>One of RESOURCE (value will be interpreted as resource
      URI), LITERAL (string literal) or BNODE (value will be
      interpreted as bnode identifier).</td>
      <td></td>
    </tr>
    <tr>
      <td>errorString</td>
      <td>Error string that should be written as value, if the
      input string is not a valid value for the value type (e.g.
      not an URI if it's a RESOURCE).</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="7">sqlmap</td>
      <td rowspan="7">Performs a SQL lookup for a given key with a
      given SQL query.</td>
      <td>databaseType</td>
      <td>default = mysql</td>
      <td></td>
    </tr>
    <tr>
      <td>host</td>
      <td>the host of the database, e.g., localhost (default =
      localhost)</td>
      <td></td>
    </tr>
    <tr>
      <td>port</td>
      <td>the port of the database, e.g., 3306 (default =
      3306)</td>
      <td></td>
    </tr>
    <tr>
      <td>database</td>
      <td>the name of the database</td>
      <td></td>
    </tr>
    <tr>
      <td>login</td>
      <td>the username that should be utilised to connect to the
      database</td>
      <td></td>
    </tr>
    <tr>
      <td>password</td>
      <td>the password that should be utilised to connect to the
      database</td>
      <td></td>
    </tr>
    <tr>
      <td>query</td>
      <td>the prepared SQL statement that should be utilised to
      retrieve the value for a given key, e.g. 'SELECT value FROM
      mytable WHERE key = ?'</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>all</td>
      <td>Outputs an unnamed literal with "true" as value if all
      contained statements fire. This is essentially a conjunction
      (logical and-operation) of all contained statements. The name
      and value generated by the all-statement can be
      customised.</td>
      <td>value</td>
      <td>value that should be emitted, if this condition has been
      matched.</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>any</td>
      <td>Outputs an unnamed literal with "true" as value if any of
      the contained statements fires. This is essentially a
      disjunction (logical or-operation) of all contained
      statements. The name and value generated by the all-statement
      can be customised.</td>
      <td>value</td>
      <td>value that should be emitted, if this condition has been
      matched.</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>choose</td>
      <td>Collects all received values and emits the most preferred
      one on record end.</td>
      <td>no parameter</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>combine</td>
      <td>Collects all received values and combine them.</td>
      <td>value</td>
      <td>A template how the different values should be combined in
      a string.</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="3">dateformat</td>
      <td rowspan="3">Format a date in a specific format. Note:
      language code needs to be lowercase.</td>
      <td>inputformat</td>
      <td>Syntax corresponds to Java Date Format, default is
      dd.MM.yyyy</td>
      <td></td>
    </tr>
    <tr>
      <td>outputformat</td>
      <td>Syntax corresponds to Java Date Format, default is
      LONG</td>
      <td></td>
    </tr>
    <tr>
      <td>language</td>
      <td>2-letter language code (lowercase!)</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">lookup</td>
      <td rowspan="2">Performs a table lookup.</td>
      <td>lookupString</td>
      <td>A map or uploaded file that contains key/value
      pairs.</td>
      <td></td>
    </tr>
    <tr>
      <td>default</td>
      <td>Value used if no corresponding key is found.</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>none</td>
      <td>Outputs an unnamed literal with "true" as value if none
      of the contained statements fires. This is essentially a
      logical not operation. The value generated by the
      none-statement can be customised.</td>
      <td>value</td>
      <td>value that should be emitted, if this condition has been
      matched.</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>setreplace</td>
      <td>Replaces strings based on a replacement
      table.</td>
      <td>lookupString</td>
      <td>A map or uploaded file that contains key/value
      pairs.</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="3">timestamp</td>
      <td rowspan="3">Current timestamp/time.</td>
      <td>format</td>
      <td>Syntax corresponds to Java Date Format (e.g. yyyy-MM-dd
      HH:mm), default is unix timestamp</td>
      <td></td>
    </tr>
    <tr>
      <td>timezone</td>
      <td>Default timezone is UTC, allowed example is
      Europe/Berlin</td>
      <td></td>
    </tr>
    <tr>
      <td>language</td>
      <td>2-letter language code (lowercase!)</td>
      <td></td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="8">sql-db-request</td>
      <td rowspan="8">Executes a prepared SQL statement to a SQL database for a given key. This function can return multiple values for one key (as opposite to the resultset of the sqlmap function (which is 1, since it's a map)</td>
      <td>databaseType</td>
      <td>default = mysql</td>
      <td>mysql</td>
    </tr>
    <tr>
      <td>host</td>
      <td>the host of the database (default = localhost)</td>
      <td>localhost</td>
    </tr>
    <tr>
      <td>port</td>
      <td>the port of the database (default = 3306)</td>
      <td>3306</td>
    </tr>
    <tr>
      <td>database</td>
      <td>the name of the database</td>
      <td></td>
    </tr>
    <tr>
      <td>login</td>
      <td>the username that should be utilised to connect to the database</td>
      <td></td>
    </tr>
    <tr>
      <td>password</td>
      <td>the password that should be utilised to connect to the database</td>
      <td></td>
    </tr>
    <tr>
      <td>query</td>
      <td>the prepared SQL statement that should be utilised to retrieve the value for a given key.</td>
      <td>SELECT value FROM mytable WHERE key = ?</td>
    </tr>
    <tr>
      <td>driver</td>
      <td>the JDBC driver that should be utilised to connect to the database (default = com.mysql.jdbc.Driver; note: the database driver needs to be part of the classpath of the execution environment)</td>
      <td>com.mysql.jdbc.Driver</td>
    </tr>
    <tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td rowspan="2">ifelse</td>
      <td rowspan="2">Allows to choose between two different inputs. If the if-input emits, then the else-input will be ignored (vice versa).</td>
      <td>if</td>
      <td>the first part</td>
      <td></td>
    </tr>
    <tr>
      <td>else</td>
      <td>the second part (alternative)</td>
      <td></td>
    </tr>
<tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>siphash</td>
      <td>SipHash hashing.</td>
<td>no parameter</td>
      <td></td>
      <td></td>
    </tr>
<tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>base64</td>
      <td>Base64 hashing.</td>
<td>no parameter</td>
      <td></td>
      <td></td>
    </tr>
<tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>tail</td>
      <td>Emit all received literals except of the first one.</td>
<td>no parameter</td>
      <td></td>
      <td></td>
    </tr>
<tr>
      <td colspan="5"></td>
    </tr>
    <tr>
      <td>head</td>
      <td>Emit only the first literal (all others are dropped).</td>
<td>no parameter</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>


-----------------------------------
### D:SWARM Help - Step by Step

* next: [[Mapping and Transformation Examples]]
* previous: [[Define Filters]]
<a name="ElasticQuery"></a>

## ElasticQuery
ElasticSearch Query.Top level object used to create an elasticsearch query object.

**Kind**: global class  

* [ElasticQuery](#ElasticQuery)
    * [.setQuery(query)](#ElasticQuery+setQuery)
    * [.setFilter(filter)](#ElasticQuery+setFilter)
    * [.setPostFilter(postFilter)](#ElasticQuery+setPostFilter)
    * [.setSort()](#ElasticQuery+setSort)
    * [.setIncludeFields(includes)](#ElasticQuery+setIncludeFields)
    * [.setExcludeFields(excludes)](#ElasticQuery+setExcludeFields)
    * [.addAggregation(aggObject, [aggName])](#ElasticQuery+addAggregation)
    * ~~[.disableTermCaching()](#ElasticQuery+disableTermCaching)~~

<a name="ElasticQuery+setQuery"></a>

### elasticQuery.setQuery(query)
Sets the query to an instance of an Elastic query.

**Kind**: instance method of <code>[ElasticQuery](#ElasticQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>Filter</code> | instance of ./elasticsearch/queries query. |

<a name="ElasticQuery+setFilter"></a>

### elasticQuery.setFilter(filter)
Sets the query filter to an instance of an Elastic Filter.

**Kind**: instance method of <code>[ElasticQuery](#ElasticQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| filter | <code>Filter</code> | instance of ./elasticsearch/filters filter. |

<a name="ElasticQuery+setPostFilter"></a>

### elasticQuery.setPostFilter(postFilter)
Sets the post_filter to an instance of an Elastic Filter.

**Kind**: instance method of <code>[ElasticQuery](#ElasticQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| postFilter | <code>Filter</code> | instance of ./elasticsearch/filters filter. |

<a name="ElasticQuery+setSort"></a>

### elasticQuery.setSort()
Sets the sort to the specified field name (also supports _doc for natural sort).

**Kind**: instance method of <code>[ElasticQuery](#ElasticQuery)</code>  
<a name="ElasticQuery+setIncludeFields"></a>

### elasticQuery.setIncludeFields(includes)
Tells which source fields to include.

**Kind**: instance method of <code>[ElasticQuery](#ElasticQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| includes | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> &#124; <code>boolean</code> | Fields to include in source. Set to false instead of array to not return _source. |

<a name="ElasticQuery+setExcludeFields"></a>

### elasticQuery.setExcludeFields(excludes)
Tells which source field or fields to exclude.

**Kind**: instance method of <code>[ElasticQuery](#ElasticQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| excludes | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | Fields to exclude in source. |

<a name="ElasticQuery+addAggregation"></a>

### elasticQuery.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the query.

**Kind**: instance method of <code>[ElasticQuery](#ElasticQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>Aggregation</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="ElasticQuery+disableTermCaching"></a>

### ~~elasticQuery.disableTermCaching()~~
***Deprecated***

Sets _cache = false on all term and terms filter paramsOnly applied during serialization.

**Kind**: instance method of <code>[ElasticQuery](#ElasticQuery)</code>  

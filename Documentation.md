## Classes

* [Aggregation](#Aggregation)
    * [new Aggregation(type, [field])](#new_Aggregation_new)
    * [.setName(name)](#Aggregation+setName)
    * [.getName()](#Aggregation+getName) ΓçÆ <code>string</code>
* [CardinalityAgg](#CardinalityAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new CardinalityAgg(field)](#new_CardinalityAgg_new)
    * [.getName()](#CardinalityAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)
* [DateHistogramAgg](#DateHistogramAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new DateHistogramAgg(field, interval, format)](#new_DateHistogramAgg_new)
    * [.getName()](#DateHistogramAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)
* [FilteredAgg](#FilteredAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new FilteredAgg(innerAgg, innerFilter, innerAggname)](#new_FilteredAgg_new)
    * [.getName()](#FilteredAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)
* [GeoDistanceAgg](#GeoDistanceAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new GeoDistanceAgg(field, origin, unit, rings, ringRadiusInterval)](#new_GeoDistanceAgg_new)
    * [.getName()](#GeoDistanceAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)
* [MaxAgg](#MaxAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new MaxAgg(field)](#new_MaxAgg_new)
    * [.getName()](#MaxAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)
* [NestedAgg](#NestedAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new NestedAgg(innerAgg, nestPath, innerAggName)](#new_NestedAgg_new)
    * [.getName()](#NestedAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)
* [RangeAgg](#RangeAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new RangeAgg(field, ranges)](#new_RangeAgg_new)
    * [.getName()](#RangeAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)
* [ScriptedMetricAgg](#ScriptedMetricAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new ScriptedMetricAgg(scripts)](#new_ScriptedMetricAgg_new)
    * [.setName(name)](#Aggregation+setName)
    * [.getName()](#Aggregation+getName) ΓçÆ <code>string</code>
* [TermsAgg](#TermsAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new TermsAgg(field, [size])](#new_TermsAgg_new)
    * [.getName()](#TermsAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)
* [ElasticQuery](#ElasticQuery)
    * [.setQuery(query)](#ElasticQuery+setQuery)
    * [.setFilter(filter)](#ElasticQuery+setFilter)
    * [.setSort()](#ElasticQuery+setSort)
    * [.setIncludeFields(includes)](#ElasticQuery+setIncludeFields)
    * [.setExcludeFields(excludes)](#ElasticQuery+setExcludeFields)
    * [.addAggregation(aggObject, [aggName])](#ElasticQuery+addAggregation)
    * ~~[.disableTermCaching()](#ElasticQuery+disableTermCaching)~~
* [AndFilter](#AndFilter) ΓçÉ <code>[Filter](#Filter)</code>
    * [new AndFilter(filters)](#new_AndFilter_new)
    * [.addTerm(field, value, [noNest])](#AndFilter+addTerm)
    * [.addFilter(filter)](#AndFilter+addFilter)
* [BoolFilter](#BoolFilter) ΓçÉ <code>[Filter](#Filter)</code>
* [ElemMatchFilter](#ElemMatchFilter) ΓçÉ <code>[Filter](#Filter)</code>
* [Filter](#Filter)
* [GeoBoundingBoxFilter](#GeoBoundingBoxFilter) ΓçÉ <code>[Filter](#Filter)</code>
    * [new GeoBoundingBoxFilter(termPath, west, south, east, north)](#new_GeoBoundingBoxFilter_new)
* [GeoDistanceFilter](#GeoDistanceFilter) ΓçÉ <code>[Filter](#Filter)</code>
    * [new GeoDistanceFilter(distanceValue, distanceUnit, geoJsonArry, termPath, [cache])](#new_GeoDistanceFilter_new)
* [MissingFilter](#MissingFilter) ΓçÉ <code>[Filter](#Filter)</code>
    * [new MissingFilter(field)](#new_MissingFilter_new)
* [NestedFilter](#NestedFilter) ΓçÉ <code>[Filter](#Filter)</code>
    * [new NestedFilter(path, filter)](#new_NestedFilter_new)
* [OrFilter](#OrFilter) ΓçÉ <code>[Filter](#Filter)</code>
    * [new OrFilter(filters)](#new_OrFilter_new)
* [RangeFilter](#RangeFilter) ΓçÉ <code>[Filter](#Filter)</code>
    * [new RangeFilter(field)](#new_RangeFilter_new)
* [TermFilter](#TermFilter) ΓçÉ <code>[Filter](#Filter)</code>
    * [new TermFilter(fieldPath, value, [doNotNest])](#new_TermFilter_new)
* [BoolQuery](#BoolQuery)
    * [.setBoost(boostFactor)](#BoolQuery+setBoost)
* [MatchQuery](#MatchQuery)
    * [new MatchQuery(field, query)](#new_MatchQuery_new)
* [MultiMatchQuery](#MultiMatchQuery)
    * [new MultiMatchQuery(query, fields)](#new_MultiMatchQuery_new)
    * [.setType(type)](#MultiMatchQuery+setType)
    * [.setTieBreaker(weight)](#MultiMatchQuery+setTieBreaker)
    * [.addField(field)](#MultiMatchQuery+addField)
    * [.setBoost(boostFactor)](#MultiMatchQuery+setBoost)
* [RangeQuery](#RangeQuery)
    * [new RangeQuery(field)](#new_RangeQuery_new)
    * [.lte(value)](#RangeQuery+lte)
    * [.gte(value)](#RangeQuery+gte)
    * [.lt(value)](#RangeQuery+lt)
    * [.gt(value)](#RangeQuery+gt)
    * [.setBoost(boostFactor)](#RangeQuery+setBoost)
* [TermQuery](#TermQuery)
    * [new TermQuery(field, query)](#new_TermQuery_new)

## Functions

* [extractField()](#extractField)
* [createNested()](#createNested)
* [getPath()](#getPath)
* [createNonEnumerableProperty(scope, prop, value)](#createNonEnumerableProperty)
* [merge()](#merge)

<a name="Aggregation"></a>

## Aggregation
Base elastic aggregation.

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations.html)

**Kind**: global class  
**Todo:**: Add script option.  

* [Aggregation](#Aggregation)
    * [new Aggregation(type, [field])](#new_Aggregation_new)
    * [.setName(name)](#Aggregation+setName)
    * [.getName()](#Aggregation+getName) ΓçÆ <code>string</code>

<a name="new_Aggregation_new"></a>

### new Aggregation(type, [field])

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | Aggregation type, ex: "geo_bounds"; |
| [field] | <code>string</code> | Set the aggregation field. Commonly used in simple                       aggs such as min or max. |

<a name="Aggregation+setName"></a>

### aggregation.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.
Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.
Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[Aggregation](#Aggregation)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="Aggregation+getName"></a>

### aggregation.getName() ΓçÆ <code>string</code>
Get the name of the aggregation object.
Returns undefined if not set.

**Kind**: instance method of <code>[Aggregation](#Aggregation)</code>  
**Returns**: <code>string</code> - Name of aggregation.  
<a name="CardinalityAgg"></a>

## CardinalityAgg ΓçÉ <code>[Aggregation](#Aggregation)</code>
Elastic metrics aggregation that calculates an approximate count of distinct values for a field.

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-metrics-cardinality-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [CardinalityAgg](#CardinalityAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new CardinalityAgg(field)](#new_CardinalityAgg_new)
    * [.getName()](#CardinalityAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)

<a name="new_CardinalityAgg_new"></a>

### new CardinalityAgg(field)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Name of field to aggregate on. |

<a name="CardinalityAgg+getName"></a>

### cardinalityAgg.getName() ΓçÆ <code>string</code>
Get the name of the aggregation object.
Defaults to '{{field}}Cardinality'

**Kind**: instance method of <code>[CardinalityAgg](#CardinalityAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation.  
<a name="Aggregation+setName"></a>

### cardinalityAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.
Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.
Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[CardinalityAgg](#CardinalityAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="DateHistogramAgg"></a>

## DateHistogramAgg ΓçÉ <code>[Aggregation](#Aggregation)</code>
Elastic multi-bucket aggregation that groups by dates.

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-datehistogram-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [DateHistogramAgg](#DateHistogramAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new DateHistogramAgg(field, interval, format)](#new_DateHistogramAgg_new)
    * [.getName()](#DateHistogramAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)

<a name="new_DateHistogramAgg_new"></a>

### new DateHistogramAgg(field, interval, format)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Name of field to aggregate on. |
| interval | <code>string</code> | One of: year, quarter, month, week, day, hour, minute, or second |
| format | <code>string</code> | Date format pattern [link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-daterange-aggregation.html#date-format-pattern) |

<a name="DateHistogramAgg+getName"></a>

### dateHistogramAgg.getName() ΓçÆ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[DateHistogramAgg](#DateHistogramAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Defaults to '{{field}}DateHistogram'  
<a name="Aggregation+setName"></a>

### dateHistogramAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.
Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.
Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[DateHistogramAgg](#DateHistogramAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="FilteredAgg"></a>

## FilteredAgg ΓçÉ <code>[Aggregation](#Aggregation)</code>
Elastic Filtered Aggregation.

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-filter-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  
**Todo:**: Inherit from Aggregation using node util when prototype funcs needed.  

* [FilteredAgg](#FilteredAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new FilteredAgg(innerAgg, innerFilter, innerAggname)](#new_FilteredAgg_new)
    * [.getName()](#FilteredAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)

<a name="new_FilteredAgg_new"></a>

### new FilteredAgg(innerAgg, innerFilter, innerAggname)

| Param | Type | Description |
| --- | --- | --- |
| innerAgg | <code>[Aggregation](#Aggregation)</code> | Aggregation object to be filtered. |
| innerFilter | <code>[Filter](#Filter)</code> &#124; <code>obj</code> | Filter object to apply to the innerAgg. |
| innerAggname | <code>string</code> | innerAgg name. Defaults to filteredAggName. |

<a name="FilteredAgg+getName"></a>

### filteredAgg.getName() ΓçÆ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[FilteredAgg](#FilteredAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Defers to innerAgg object.  
<a name="Aggregation+setName"></a>

### filteredAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.
Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.
Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[FilteredAgg](#FilteredAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="GeoDistanceAgg"></a>

## GeoDistanceAgg ΓçÉ <code>[Aggregation](#Aggregation)</code>
Elastic Geo Distance Aggregation.

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-geodistance-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  
**Todo:**: Optionally pass in "ranges" array directly or provide 2 methods.  

* [GeoDistanceAgg](#GeoDistanceAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new GeoDistanceAgg(field, origin, unit, rings, ringRadiusInterval)](#new_GeoDistanceAgg_new)
    * [.getName()](#GeoDistanceAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)

<a name="new_GeoDistanceAgg_new"></a>

### new GeoDistanceAgg(field, origin, unit, rings, ringRadiusInterval)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Name of term to aggregate on. |
| origin | <code>Array.&lt;number&gt;</code> &#124; <code>string</code> | Elasticsearch geo_point type. {PS: Lat, Lon if string, [Lon, Lat] if array.} |
| unit | <code>string</code> | Elasticsearch geo distance unit. @default 'm' |
| rings | <code>int</code> | Number of concentric distance rings to bucket by. |
| ringRadiusInterval | <code>number</code> | For each concetric ring, increase radius but this many units. |

<a name="GeoDistanceAgg+getName"></a>

### geoDistanceAgg.getName() ΓçÆ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[GeoDistanceAgg](#GeoDistanceAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Defaults to '{{field}}GeoDistance'  
<a name="Aggregation+setName"></a>

### geoDistanceAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.
Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.
Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[GeoDistanceAgg](#GeoDistanceAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="MaxAgg"></a>

## MaxAgg ΓçÉ <code>[Aggregation](#Aggregation)</code>
Elastic metrics aggregation that calculates the max value for the field.

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-metrics-max-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [MaxAgg](#MaxAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new MaxAgg(field)](#new_MaxAgg_new)
    * [.getName()](#MaxAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)

<a name="new_MaxAgg_new"></a>

### new MaxAgg(field)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Name of field to aggregate on. |

<a name="MaxAgg+getName"></a>

### maxAgg.getName() ΓçÆ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[MaxAgg](#MaxAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Default to '{{field}}Max'  
<a name="Aggregation+setName"></a>

### maxAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.
Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.
Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[MaxAgg](#MaxAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="NestedAgg"></a>

## NestedAgg ΓçÉ <code>[Aggregation](#Aggregation)</code>
Elastic Nested Aggregation.
Wraps other aggregation instances.

Structure works around [this issue](https://github.com/elasticsearch/elasticsearch/issues/4449)

{nested: { path: 'pathstring' }, aggs: { 'innerAggName': { AGGREGATION } }}

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-nested-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  
**Todo:**: allow multiple 'this.aggs'  

* [NestedAgg](#NestedAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new NestedAgg(innerAgg, nestPath, innerAggName)](#new_NestedAgg_new)
    * [.getName()](#NestedAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)

<a name="new_NestedAgg_new"></a>

### new NestedAgg(innerAgg, nestPath, innerAggName)

| Param | Type | Description |
| --- | --- | --- |
| innerAgg | <code>[Aggregation](#Aggregation)</code> | Inner aggregation object. |
| nestPath | <code>string</code> | @optional path of nested document fields.                                       If not provided, expects innerAgg to have a 'field' property and will infer.                                      Ex: innerAgg field='x.y.z', path will be 'x.y'. |
| innerAggName | <code>string</code> | @optional Aggregation name for inner agg. |

<a name="NestedAgg+getName"></a>

### nestedAgg.getName() ΓçÆ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[NestedAgg](#NestedAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Defers to innerAgg object.  
<a name="Aggregation+setName"></a>

### nestedAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.
Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.
Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[NestedAgg](#NestedAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="RangeAgg"></a>

## RangeAgg ΓçÉ <code>[Aggregation](#Aggregation)</code>
Elastic multi-bucket aggregation that groups by defined ranges.

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-range-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [RangeAgg](#RangeAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new RangeAgg(field, ranges)](#new_RangeAgg_new)
    * [.getName()](#RangeAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)

<a name="new_RangeAgg_new"></a>

### new RangeAgg(field, ranges)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Name of field to aggregate on. |
| ranges | <code>Array.&lt;Object&gt;</code> | Array of objects containing 'to' and 'from' properties for each bucket. |

<a name="RangeAgg+getName"></a>

### rangeAgg.getName() ΓçÆ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[RangeAgg](#RangeAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Default to '{{field}}Range'  
<a name="Aggregation+setName"></a>

### rangeAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.
Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.
Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[RangeAgg](#RangeAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="ScriptedMetricAgg"></a>

## ScriptedMetricAgg ΓçÉ <code>[Aggregation](#Aggregation)</code>
Elastic metrics aggregation that executes map-reduce style scripts.

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-metrics-scripted-metric-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [ScriptedMetricAgg](#ScriptedMetricAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new ScriptedMetricAgg(scripts)](#new_ScriptedMetricAgg_new)
    * [.setName(name)](#Aggregation+setName)
    * [.getName()](#Aggregation+getName) ΓçÆ <code>string</code>

<a name="new_ScriptedMetricAgg_new"></a>

### new ScriptedMetricAgg(scripts)

| Param | Type | Description |
| --- | --- | --- |
| scripts | <code>Object</code> | Scripts object containing map-reduce logic.  { 'init_script': 'script',  'map_script':'script', 'combine_script':'script', 'reduce_script':'script' } |

<a name="Aggregation+setName"></a>

### scriptedMetricAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.
Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.
Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[ScriptedMetricAgg](#ScriptedMetricAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="Aggregation+getName"></a>

### scriptedMetricAgg.getName() ΓçÆ <code>string</code>
Get the name of the aggregation object.
Returns undefined if not set.

**Kind**: instance method of <code>[ScriptedMetricAgg](#ScriptedMetricAgg)</code>  
**Returns**: <code>string</code> - Name of aggregation.  
<a name="TermsAgg"></a>

## TermsAgg ΓçÉ <code>[Aggregation](#Aggregation)</code>
Elastic metrics aggregation that calculates an approximate count of distinct values for a field.

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-metrics-cardinality-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [TermsAgg](#TermsAgg) ΓçÉ <code>[Aggregation](#Aggregation)</code>
    * [new TermsAgg(field, [size])](#new_TermsAgg_new)
    * [.getName()](#TermsAgg+getName) ΓçÆ <code>string</code>
    * [.setName(name)](#Aggregation+setName)

<a name="new_TermsAgg_new"></a>

### new TermsAgg(field, [size])

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Name of field to aggregate on. |
| [size] | <code>int</code> | Number of buckets to return.                        Size 0 returns all buckets. |

<a name="TermsAgg+getName"></a>

### termsAgg.getName() ΓçÆ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[TermsAgg](#TermsAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Default to '{{field}}Terms'  
<a name="Aggregation+setName"></a>

### termsAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.
Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.
Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[TermsAgg](#TermsAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="ElasticQuery"></a>

## ElasticQuery
ElasticSearch Query.
Top level object used to create an elasticsearch query object.

**Kind**: global class  

* [ElasticQuery](#ElasticQuery)
    * [.setQuery(query)](#ElasticQuery+setQuery)
    * [.setFilter(filter)](#ElasticQuery+setFilter)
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
| query | <code>[Filter](#Filter)</code> | instance of ./elasticsearch/queries query. |

<a name="ElasticQuery+setFilter"></a>

### elasticQuery.setFilter(filter)
Sets the query filter to an instance of an Elastic Filter.

**Kind**: instance method of <code>[ElasticQuery](#ElasticQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| filter | <code>[Filter](#Filter)</code> | instance of ./elasticsearch/filters filter. |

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
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="ElasticQuery+disableTermCaching"></a>

### ~~elasticQuery.disableTermCaching()~~
***Deprecated***

Sets _cache = false on all term and terms filter params
Only applied during serialization.

**Kind**: instance method of <code>[ElasticQuery](#ElasticQuery)</code>  
<a name="AndFilter"></a>

## AndFilter ΓçÉ <code>[Filter](#Filter)</code>
ElasticSearch And filter.

[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-and-filter.html)

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  

* [AndFilter](#AndFilter) ΓçÉ <code>[Filter](#Filter)</code>
    * [new AndFilter(filters)](#new_AndFilter_new)
    * [.addTerm(field, value, [noNest])](#AndFilter+addTerm)
    * [.addFilter(filter)](#AndFilter+addFilter)

<a name="new_AndFilter_new"></a>

### new AndFilter(filters)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| filters | <code>[Filter](#Filter)</code> &#124; <code>[Array.&lt;Filter&gt;](#Filter)</code> | <code>[]</code> | Filters to logically AND together. Can be a single filter. |

<a name="AndFilter+addTerm"></a>

### andFilter.addTerm(field, value, [noNest])
Shorthand to create and add a term filter.

**Kind**: instance method of <code>[AndFilter](#AndFilter)</code>  

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Term filter field. |
| value | <code>any</code> | Value to filter on. |
| [noNest] | <code>bool</code> | If true, term filter will not automatically infer nesting. |

<a name="AndFilter+addFilter"></a>

### andFilter.addFilter(filter)
Add a filter.

**Kind**: instance method of <code>[AndFilter](#AndFilter)</code>  

| Param | Type | Description |
| --- | --- | --- |
| filter | <code>[Filter](#Filter)</code> | Filter instance to add. |

<a name="BoolFilter"></a>

## BoolFilter ΓçÉ <code>[Filter](#Filter)</code>
ElasticSearch Bool filter.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
**{@link**: http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-bool-filter.html|link}  
<a name="ElemMatchFilter"></a>

## ElemMatchFilter ΓçÉ <code>[Filter](#Filter)</code>
Abstraction that mimics mongoDB's $elemMatch.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="Filter"></a>

## Filter
Base filter class.
Placeholder.

**Kind**: global class  
<a name="GeoBoundingBoxFilter"></a>

## GeoBoundingBoxFilter ΓçÉ <code>[Filter](#Filter)</code>
ElasticSearch geo bounding box filter.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
**Todo**

- [ ] implement base filter with cache control
Note: lon before lat, to match GeoJson spec.

If you have 2 points [Southwest, Northeast], pass lon1, lat1, lon2, lat2

<a name="new_GeoBoundingBoxFilter_new"></a>

### new GeoBoundingBoxFilter(termPath, west, south, east, north)
**Returns**: <code>[Filter](#Filter)</code> - Filter object constructed. Serializes to geo filter.  

| Param | Type | Description |
| --- | --- | --- |
| termPath | <code>string</code> | document path to term containing location. |
| west | <code>string</code> &#124; <code>number</code> | Longitude of WESTERN point. |
| south | <code>string</code> &#124; <code>number</code> | Latitude of SOUTHERN point. |
| east | <code>string</code> &#124; <code>number</code> | Longitude of EASTERN point. |
| north | <code>string</code> &#124; <code>number</code> | Latitude of NORTHERN point. |

<a name="GeoDistanceFilter"></a>

## GeoDistanceFilter ΓçÉ <code>[Filter](#Filter)</code>
ElasticSearch geo distance filter.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="new_GeoDistanceFilter_new"></a>

### new GeoDistanceFilter(distanceValue, distanceUnit, geoJsonArry, termPath, [cache])

| Param | Type | Description |
| --- | --- | --- |
| distanceValue | <code>number</code> | Distance scalar. |
| distanceUnit | <code>string</code> | Distance unit: See bit.ly/1yjZaiy |
| geoJsonArry | <code>Array.&lt;number&gt;</code> | [lon, lat] to match GeoJson spec. |
| termPath | <code>string</code> | document path to term containing location. |
| [cache] | <code>bool</code> | Determine whether to cache the filter. Defaults to true. |

<a name="MissingFilter"></a>

## MissingFilter ΓçÉ <code>[Filter](#Filter)</code>
Elasticsearch Missing filter

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="new_MissingFilter_new"></a>

### new MissingFilter(field)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Field for missing filter. |

<a name="NestedFilter"></a>

## NestedFilter ΓçÉ <code>[Filter](#Filter)</code>
Elasticsearch Nested filter.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="new_NestedFilter_new"></a>

### new NestedFilter(path, filter)

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | Nest path for document to filter. |
| filter | <code>[Filter](#Filter)</code> | Elastic filter instance to filter on the path. |

<a name="OrFilter"></a>

## OrFilter ΓçÉ <code>[Filter](#Filter)</code>
ElasticSearch Or filter.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="new_OrFilter_new"></a>

### new OrFilter(filters)

| Param | Type | Description |
| --- | --- | --- |
| filters | <code>[Filter](#Filter)</code> &#124; <code>[Array.&lt;Filter&gt;](#Filter)</code> | Filters to logically OR together. Can be a single filter. |

<a name="RangeFilter"></a>

## RangeFilter ΓçÉ <code>[Filter](#Filter)</code>
ElasticSearch Range filter.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="new_RangeFilter_new"></a>

### new RangeFilter(field)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Name of field to filter. |

<a name="TermFilter"></a>

## TermFilter ΓçÉ <code>[Filter](#Filter)</code>
Elastic Term or Terms filter. Automatically handles nested term filters if necessary.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="new_TermFilter_new"></a>

### new TermFilter(fieldPath, value, [doNotNest])

| Param | Type | Description |
| --- | --- | --- |
| fieldPath | <code>string</code> | Field property - can be nested [x.y]. |
| value | <code>any</code> | Value to match property. |
| [doNotNest] | <code>bool</code> | If true, will not automatically create nested term. |

<a name="BoolQuery"></a>

## BoolQuery
ElasticSearch boolean query.
[http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-bool-query.html](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-bool-query.html)

**Kind**: global class  
<a name="BoolQuery+setBoost"></a>

### boolQuery.setBoost(boostFactor)
Set query boost.

**Kind**: instance method of <code>[BoolQuery](#BoolQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| boostFactor | <code>number</code> | Number, string representation                             of number, or undefined to unset. |

<a name="MatchQuery"></a>

## MatchQuery
Elastic Match query

**Kind**: global class  
<a name="new_MatchQuery_new"></a>

### new MatchQuery(field, query)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Field to match against. |
| query | <code>string</code> | Query to match againt. |

<a name="MultiMatchQuery"></a>

## MultiMatchQuery
Elastic match query allowing multiple fields.
[http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-multi-match-query.html](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-multi-match-query.html)

**Kind**: global class  

* [MultiMatchQuery](#MultiMatchQuery)
    * [new MultiMatchQuery(query, fields)](#new_MultiMatchQuery_new)
    * [.setType(type)](#MultiMatchQuery+setType)
    * [.setTieBreaker(weight)](#MultiMatchQuery+setTieBreaker)
    * [.addField(field)](#MultiMatchQuery+addField)
    * [.setBoost(boostFactor)](#MultiMatchQuery+setBoost)

<a name="new_MultiMatchQuery_new"></a>

### new MultiMatchQuery(query, fields)

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | query string |
| fields | <code>Array.&lt;string&gt;</code> | Array of fields to query on. |

<a name="MultiMatchQuery+setType"></a>

### multiMatchQuery.setType(type)
Set the query type.

**Kind**: instance method of <code>[MultiMatchQuery](#MultiMatchQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | Type of multi_match query. Default is "best_fields";  [http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-multi-match-query.html#multi-match-types](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-multi-match-query.html#multi-match-types) |

<a name="MultiMatchQuery+setTieBreaker"></a>

### multiMatchQuery.setTieBreaker(weight)
Set a tie breaker for the query to reduce the weight of additional matching fields.

**Kind**: instance method of <code>[MultiMatchQuery](#MultiMatchQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| weight | <code>Array.&lt;number&gt;</code> | Number between 0 and 1. |

<a name="MultiMatchQuery+addField"></a>

### multiMatchQuery.addField(field)
Add provided field to match queries.

**Kind**: instance method of <code>[MultiMatchQuery](#MultiMatchQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Name of field, wildcards allowed. |

<a name="MultiMatchQuery+setBoost"></a>

### multiMatchQuery.setBoost(boostFactor)
Set query boost.

**Kind**: instance method of <code>[MultiMatchQuery](#MultiMatchQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| boostFactor | <code>number</code> | Number, string representation                             of number, or undefined to unset. |

<a name="RangeQuery"></a>

## RangeQuery
Elastic Range query.

**Kind**: global class  

* [RangeQuery](#RangeQuery)
    * [new RangeQuery(field)](#new_RangeQuery_new)
    * [.lte(value)](#RangeQuery+lte)
    * [.gte(value)](#RangeQuery+gte)
    * [.lt(value)](#RangeQuery+lt)
    * [.gt(value)](#RangeQuery+gt)
    * [.setBoost(boostFactor)](#RangeQuery+setBoost)

<a name="new_RangeQuery_new"></a>

### new RangeQuery(field)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Field to range against. |

<a name="RangeQuery+lte"></a>

### rangeQuery.lte(value)
Set less than/ equal to.

**Kind**: instance method of <code>[RangeQuery](#RangeQuery)</code>  

| Param | Type |
| --- | --- |
| value | <code>any</code> | 

<a name="RangeQuery+gte"></a>

### rangeQuery.gte(value)
Set greater than/ equal to.

**Kind**: instance method of <code>[RangeQuery](#RangeQuery)</code>  

| Param | Type |
| --- | --- |
| value | <code>any</code> | 

<a name="RangeQuery+lt"></a>

### rangeQuery.lt(value)
Set less than.

**Kind**: instance method of <code>[RangeQuery](#RangeQuery)</code>  

| Param | Type |
| --- | --- |
| value | <code>any</code> | 

<a name="RangeQuery+gt"></a>

### rangeQuery.gt(value)
Set greater than.

**Kind**: instance method of <code>[RangeQuery](#RangeQuery)</code>  

| Param | Type |
| --- | --- |
| value | <code>any</code> | 

<a name="RangeQuery+setBoost"></a>

### rangeQuery.setBoost(boostFactor)
Set query boost.

**Kind**: instance method of <code>[RangeQuery](#RangeQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| boostFactor | <code>number</code> | Number, string representation                             of number, or undefined to unset. |

<a name="TermQuery"></a>

## TermQuery
Elastic Term query for not analyzed fields.

**Kind**: global class  
<a name="new_TermQuery_new"></a>

### new TermQuery(field, query)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Field to match against. |
| query | <code>string</code> | Query to match againt. |

<a name="extractField"></a>

## extractField()
Gets the path to the parent object of the desired property.
EX: 'w.x.y.z' returns 'w.x.y' as a string.

**Kind**: global function  
<a name="createNested"></a>

## createNested()
This filter automatically becomes a Nested filter if it detects depth.

**Kind**: global function  
<a name="getPath"></a>

## getPath()
Gets the path to the parent object of the desired property.
EX: 'w.x.y.z' returns 'w.x.y' as a string.

**Kind**: global function  
<a name="createNonEnumerableProperty"></a>

## createNonEnumerableProperty(scope, prop, value)
Assign property as non-enumerable property - won't serialize/iterate but can be accessed.
Use this to set attributes while maintaining valid elastic fields.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| scope | <code>object</code> | Object to set the property on. Usually 'this'; |
| prop | <code>string</code> | Property to set as non enumerable. |
| value | <code>anything</code> | Sets the property to this value. |

<a name="merge"></a>

## merge()
Merges two objects, concatonating matching arrays instead of overwriting them.

**Kind**: global function  

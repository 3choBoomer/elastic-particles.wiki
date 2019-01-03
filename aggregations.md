## Classes

* [Aggregation](#Aggregation)
    * [new Aggregation(type, [field], [respectPostFilter])](#new_Aggregation_new)
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
    * [.getName()](#Aggregation+getName) ⇒ <code>string</code>
* [CardinalityAgg](#CardinalityAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new CardinalityAgg(field, [respectPostFilter])](#new_CardinalityAgg_new)
    * [.getName()](#CardinalityAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
* [DateHistogramAgg](#DateHistogramAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new DateHistogramAgg(field, interval, format, [respectPostFilter])](#new_DateHistogramAgg_new)
    * [.getName()](#DateHistogramAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
* [FilteredAgg](#FilteredAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new FilteredAgg(innerAgg, innerFilter, [innerAggName])](#new_FilteredAgg_new)
    * [.getName()](#FilteredAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
* [GeoDistanceAgg](#GeoDistanceAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new GeoDistanceAgg(field, origin, unit, rings, ringRadiusInterval, [respectPostFilter])](#new_GeoDistanceAgg_new)
    * [.getName()](#GeoDistanceAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
* [MaxAgg](#MaxAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new MaxAgg(field, [respectPostFilter])](#new_MaxAgg_new)
    * [.getName()](#MaxAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
* [NestedAgg](#NestedAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new NestedAgg(innerAgg, nestPath, [innerAggName], [respectPostFilter])](#new_NestedAgg_new)
    * [.getName()](#NestedAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
* [RangeAgg](#RangeAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new RangeAgg(field, ranges, [respectPostFilter])](#new_RangeAgg_new)
    * [.getName()](#RangeAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
* [ScriptedMetricAgg](#ScriptedMetricAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new ScriptedMetricAgg(scripts, [respectPostFilter])](#new_ScriptedMetricAgg_new)
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
    * [.getName()](#Aggregation+getName) ⇒ <code>string</code>
* [TermsAgg](#TermsAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new TermsAgg(field, [size], [respectPostFilter])](#new_TermsAgg_new)
    * [.getName()](#TermsAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)

## Functions

* [extractField()](#extractField)

<a name="Aggregation"></a>

## Aggregation
Base elastic aggregation.[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations.html)

**Kind**: global class  
**Todo:**: Add script option.  

* [Aggregation](#Aggregation)
    * [new Aggregation(type, [field], [respectPostFilter])](#new_Aggregation_new)
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
    * [.getName()](#Aggregation+getName) ⇒ <code>string</code>

<a name="new_Aggregation_new"></a>

### new Aggregation(type, [field], [respectPostFilter])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| type | <code>string</code> |  | Aggregation type, ex: "geo_bounds"; |
| [field] | <code>string</code> |  | Set the aggregation field. Commonly used in simple aggs such as min or max. |
| [respectPostFilter] | <code>boolean</code> | <code>false</code> | flag to respect any post_filters by applying the filter to the aggregation. Defaults to false. |

<a name="Aggregation+addAggregation"></a>

### aggregation.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the aggregation. Used to do aggregation on multiple items.

**Kind**: instance method of <code>[Aggregation](#Aggregation)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="Aggregation+setName"></a>

### aggregation.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[Aggregation](#Aggregation)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="Aggregation+getName"></a>

### aggregation.getName() ⇒ <code>string</code>
Get the name of the aggregation object.Returns undefined if not set.

**Kind**: instance method of <code>[Aggregation](#Aggregation)</code>  
**Returns**: <code>string</code> - Name of aggregation.  
<a name="CardinalityAgg"></a>

## CardinalityAgg ⇐ <code>[Aggregation](#Aggregation)</code>
Elastic metrics aggregation that calculates an approximate count of distinct values for a field.[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-metrics-cardinality-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [CardinalityAgg](#CardinalityAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new CardinalityAgg(field, [respectPostFilter])](#new_CardinalityAgg_new)
    * [.getName()](#CardinalityAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)

<a name="new_CardinalityAgg_new"></a>

### new CardinalityAgg(field, [respectPostFilter])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| field | <code>string</code> |  | Name of field to aggregate on. |
| [respectPostFilter] | <code>boolean</code> | <code>false</code> | flag to respect any post_filters by applying the filter to the aggregation. Defaults to false. |

<a name="CardinalityAgg+getName"></a>

### cardinalityAgg.getName() ⇒ <code>string</code>
Get the name of the aggregation object.Defaults to '{{field}}Cardinality'

**Kind**: instance method of <code>[CardinalityAgg](#CardinalityAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation.  
<a name="Aggregation+addAggregation"></a>

### cardinalityAgg.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the aggregation. Used to do aggregation on multiple items.

**Kind**: instance method of <code>[CardinalityAgg](#CardinalityAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="Aggregation+setName"></a>

### cardinalityAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[CardinalityAgg](#CardinalityAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="DateHistogramAgg"></a>

## DateHistogramAgg ⇐ <code>[Aggregation](#Aggregation)</code>
Elastic multi-bucket aggregation that groups by dates.[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-datehistogram-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [DateHistogramAgg](#DateHistogramAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new DateHistogramAgg(field, interval, format, [respectPostFilter])](#new_DateHistogramAgg_new)
    * [.getName()](#DateHistogramAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)

<a name="new_DateHistogramAgg_new"></a>

### new DateHistogramAgg(field, interval, format, [respectPostFilter])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| field | <code>string</code> |  | Name of field to aggregate on. |
| interval | <code>string</code> |  | One of: year, quarter, month, week, day, hour, minute, or second |
| format | <code>string</code> |  | Date format pattern [link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-daterange-aggregation.html#date-format-pattern) |
| [respectPostFilter] |  | <code>false</code> | flag to respect any post_filters by applying the filter to the aggregation. Defaults to false. |

<a name="DateHistogramAgg+getName"></a>

### dateHistogramAgg.getName() ⇒ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[DateHistogramAgg](#DateHistogramAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Defaults to '{{field}}DateHistogram'  
<a name="Aggregation+addAggregation"></a>

### dateHistogramAgg.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the aggregation. Used to do aggregation on multiple items.

**Kind**: instance method of <code>[DateHistogramAgg](#DateHistogramAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="Aggregation+setName"></a>

### dateHistogramAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[DateHistogramAgg](#DateHistogramAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="FilteredAgg"></a>

## FilteredAgg ⇐ <code>[Aggregation](#Aggregation)</code>
Elastic Filtered Aggregation.[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-filter-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  
**Todo:**: Inherit from Aggregation using node util when prototype funcs needed.  

* [FilteredAgg](#FilteredAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new FilteredAgg(innerAgg, innerFilter, [innerAggName])](#new_FilteredAgg_new)
    * [.getName()](#FilteredAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)

<a name="new_FilteredAgg_new"></a>

### new FilteredAgg(innerAgg, innerFilter, [innerAggName])

| Param | Type | Description |
| --- | --- | --- |
| innerAgg | <code>[Aggregation](#Aggregation)</code> | Aggregation object to be filtered. |
| innerFilter | <code>Filter</code> &#124; <code>Object</code> | Filter object to apply to the innerAgg. |
| [innerAggName] | <code>string</code> | innerAgg name. Defaults to filteredAggName. |

<a name="FilteredAgg+getName"></a>

### filteredAgg.getName() ⇒ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[FilteredAgg](#FilteredAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Defers to innerAgg object.  
<a name="Aggregation+addAggregation"></a>

### filteredAgg.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the aggregation. Used to do aggregation on multiple items.

**Kind**: instance method of <code>[FilteredAgg](#FilteredAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="Aggregation+setName"></a>

### filteredAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[FilteredAgg](#FilteredAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="GeoDistanceAgg"></a>

## GeoDistanceAgg ⇐ <code>[Aggregation](#Aggregation)</code>
Elastic Geo Distance Aggregation.[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-geodistance-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  
**Todo:**: Optionally pass in "ranges" array directly or provide 2 methods.  

* [GeoDistanceAgg](#GeoDistanceAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new GeoDistanceAgg(field, origin, unit, rings, ringRadiusInterval, [respectPostFilter])](#new_GeoDistanceAgg_new)
    * [.getName()](#GeoDistanceAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)

<a name="new_GeoDistanceAgg_new"></a>

### new GeoDistanceAgg(field, origin, unit, rings, ringRadiusInterval, [respectPostFilter])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| field | <code>string</code> |  | Name of term to aggregate on. |
| origin | <code>Array.&lt;number&gt;</code> &#124; <code>string</code> |  | Elasticsearch geo_point type. {PS: Lat, Lon if string, [Lon, Lat] if array.} |
| unit | <code>string</code> |  | Elasticsearch geo distance unit. @default 'm' |
| rings | <code>int</code> |  | Number of concentric distance rings to bucket by. |
| ringRadiusInterval | <code>number</code> |  | For each concetric ring, increase radius but this many units. |
| [respectPostFilter] |  | <code>false</code> | flag to respect any post_filters by applying the filter to the aggregation. Defaults to false. |

<a name="GeoDistanceAgg+getName"></a>

### geoDistanceAgg.getName() ⇒ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[GeoDistanceAgg](#GeoDistanceAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Defaults to '{{field}}GeoDistance'  
<a name="Aggregation+addAggregation"></a>

### geoDistanceAgg.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the aggregation. Used to do aggregation on multiple items.

**Kind**: instance method of <code>[GeoDistanceAgg](#GeoDistanceAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="Aggregation+setName"></a>

### geoDistanceAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[GeoDistanceAgg](#GeoDistanceAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="MaxAgg"></a>

## MaxAgg ⇐ <code>[Aggregation](#Aggregation)</code>
Elastic metrics aggregation that calculates the max value for the field.[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-metrics-max-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [MaxAgg](#MaxAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new MaxAgg(field, [respectPostFilter])](#new_MaxAgg_new)
    * [.getName()](#MaxAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)

<a name="new_MaxAgg_new"></a>

### new MaxAgg(field, [respectPostFilter])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| field | <code>string</code> |  | Name of field to aggregate on. |
| [respectPostFilter] |  | <code>false</code> | flag to respect any post_filters by applying the filter to the aggregation. Defaults to false. |

<a name="MaxAgg+getName"></a>

### maxAgg.getName() ⇒ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[MaxAgg](#MaxAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Default to '{{field}}Max'  
<a name="Aggregation+addAggregation"></a>

### maxAgg.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the aggregation. Used to do aggregation on multiple items.

**Kind**: instance method of <code>[MaxAgg](#MaxAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="Aggregation+setName"></a>

### maxAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[MaxAgg](#MaxAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="NestedAgg"></a>

## NestedAgg ⇐ <code>[Aggregation](#Aggregation)</code>
Elastic Nested Aggregation.Wraps other aggregation instances.Structure works around [this issue](https://github.com/elasticsearch/elasticsearch/issues/4449){nested: { path: 'pathstring' }, aggs: { 'innerAggName': { AGGREGATION } }}[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-nested-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  
**Todo:**: allow multiple 'this.aggs'  

* [NestedAgg](#NestedAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new NestedAgg(innerAgg, nestPath, [innerAggName], [respectPostFilter])](#new_NestedAgg_new)
    * [.getName()](#NestedAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)

<a name="new_NestedAgg_new"></a>

### new NestedAgg(innerAgg, nestPath, [innerAggName], [respectPostFilter])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| innerAgg | <code>[Aggregation](#Aggregation)</code> |  | Inner aggregation object. |
| nestPath | <code>string</code> |  | @optional path of nested document fields.                                       If not provided, expects innerAgg to have a 'field' property and will infer.                                      Ex: innerAgg field='x.y.z', path will be 'x.y'. |
| [innerAggName] | <code>string</code> |  | @optional Aggregation name for inner agg. |
| [respectPostFilter] |  | <code>false</code> | flag to respect any post_filters by applying the filter to the aggregation. Defaults to false. |

<a name="NestedAgg+getName"></a>

### nestedAgg.getName() ⇒ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[NestedAgg](#NestedAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Defers to innerAgg object.  
<a name="Aggregation+addAggregation"></a>

### nestedAgg.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the aggregation. Used to do aggregation on multiple items.

**Kind**: instance method of <code>[NestedAgg](#NestedAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="Aggregation+setName"></a>

### nestedAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[NestedAgg](#NestedAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="RangeAgg"></a>

## RangeAgg ⇐ <code>[Aggregation](#Aggregation)</code>
Elastic multi-bucket aggregation that groups by defined ranges.[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-bucket-range-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [RangeAgg](#RangeAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new RangeAgg(field, ranges, [respectPostFilter])](#new_RangeAgg_new)
    * [.getName()](#RangeAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)

<a name="new_RangeAgg_new"></a>

### new RangeAgg(field, ranges, [respectPostFilter])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| field | <code>string</code> |  | Name of field to aggregate on. |
| ranges | <code>Array.&lt;Object&gt;</code> |  | Array of objects containing 'to' and 'from' properties for each bucket. |
| [respectPostFilter] |  | <code>false</code> | flag to respect any post_filters by applying the filter to the aggregation. Defaults to false. |

<a name="RangeAgg+getName"></a>

### rangeAgg.getName() ⇒ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[RangeAgg](#RangeAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Default to '{{field}}Range'  
<a name="Aggregation+addAggregation"></a>

### rangeAgg.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the aggregation. Used to do aggregation on multiple items.

**Kind**: instance method of <code>[RangeAgg](#RangeAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="Aggregation+setName"></a>

### rangeAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[RangeAgg](#RangeAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="ScriptedMetricAgg"></a>

## ScriptedMetricAgg ⇐ <code>[Aggregation](#Aggregation)</code>
Elastic metrics aggregation that executes map-reduce style scripts.[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-metrics-scripted-metric-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [ScriptedMetricAgg](#ScriptedMetricAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new ScriptedMetricAgg(scripts, [respectPostFilter])](#new_ScriptedMetricAgg_new)
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)
    * [.getName()](#Aggregation+getName) ⇒ <code>string</code>

<a name="new_ScriptedMetricAgg_new"></a>

### new ScriptedMetricAgg(scripts, [respectPostFilter])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| scripts | <code>Object</code> |  | Scripts object containing map-reduce logic. |
| [respectPostFilter] | <code>boolean</code> | <code>false</code> | flag to respect any post_filters by applying the filter to the aggregation. Defaults to false.  { 'init_script': 'script',  'map_script':'script', 'combine_script':'script', 'reduce_script':'script' } |

<a name="Aggregation+addAggregation"></a>

### scriptedMetricAgg.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the aggregation. Used to do aggregation on multiple items.

**Kind**: instance method of <code>[ScriptedMetricAgg](#ScriptedMetricAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="Aggregation+setName"></a>

### scriptedMetricAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[ScriptedMetricAgg](#ScriptedMetricAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="Aggregation+getName"></a>

### scriptedMetricAgg.getName() ⇒ <code>string</code>
Get the name of the aggregation object.Returns undefined if not set.

**Kind**: instance method of <code>[ScriptedMetricAgg](#ScriptedMetricAgg)</code>  
**Returns**: <code>string</code> - Name of aggregation.  
<a name="TermsAgg"></a>

## TermsAgg ⇐ <code>[Aggregation](#Aggregation)</code>
Elastic metrics aggregation that calculates an approximate count of distinct values for a field.[link](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/search-aggregations-metrics-cardinality-aggregation.html)

**Kind**: global class  
**Extends:** <code>[Aggregation](#Aggregation)</code>  

* [TermsAgg](#TermsAgg) ⇐ <code>[Aggregation](#Aggregation)</code>
    * [new TermsAgg(field, [size], [respectPostFilter])](#new_TermsAgg_new)
    * [.getName()](#TermsAgg+getName) ⇒ <code>string</code>
    * [.addAggregation(aggObject, [aggName])](#Aggregation+addAggregation)
    * [.setName(name)](#Aggregation+setName)

<a name="new_TermsAgg_new"></a>

### new TermsAgg(field, [size], [respectPostFilter])

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| field | <code>string</code> |  | Name of field to aggregate on. |
| [size] | <code>int</code> |  | Number of buckets to return. Size 0 returns all buckets. |
| [respectPostFilter] |  | <code>false</code> | flag to respect any post_filters by applying the filter to the aggregation. Defaults to false. |

<a name="TermsAgg+getName"></a>

### termsAgg.getName() ⇒ <code>string</code>
Get the name of the aggregation object.

**Kind**: instance method of <code>[TermsAgg](#TermsAgg)</code>  
**Overrides:** <code>[getName](#Aggregation+getName)</code>  
**Returns**: <code>string</code> - Name of aggregation. Default to '{{field}}Terms'  
<a name="Aggregation+addAggregation"></a>

### termsAgg.addAggregation(aggObject, [aggName])
Adds an Elasticsearch Aggregation object to the aggregation. Used to do aggregation on multiple items.

**Kind**: instance method of <code>[TermsAgg](#TermsAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| aggObject | <code>[Aggregation](#Aggregation)</code> | Instance of Aggregation object. |
| [aggName] | <code>string</code> | Name of aggregation - optional. |

<a name="Aggregation+setName"></a>

### termsAgg.setName(name)
Attach a name to the aggregation object. Can be used when attaching the aggregation to a query.Convenience method to allow responsibility of the name to be given to the creator of the aggregation object.Can be accessed directly but won't show up during serialization.

**Kind**: instance method of <code>[TermsAgg](#TermsAgg)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of aggregation. |

<a name="extractField"></a>

## extractField()
Gets the path to the parent object of the desired property.EX: 'w.x.y.z' returns 'w.x.y' as a string.

**Kind**: global function  

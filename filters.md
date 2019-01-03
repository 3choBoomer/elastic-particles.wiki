## Classes

* [BoolFilter](#BoolFilter) ⇐ <code>[Filter](#Filter)</code>
* [ElemMatchFilter](#ElemMatchFilter) ⇐ <code>[Filter](#Filter)</code>
* [Filter](#Filter)
* [GeoBoundingBoxFilter](#GeoBoundingBoxFilter) ⇐ <code>[Filter](#Filter)</code>
    * [new GeoBoundingBoxFilter(termPath, west, south, east, north)](#new_GeoBoundingBoxFilter_new)
* [GeoDistanceFilter](#GeoDistanceFilter) ⇐ <code>[Filter](#Filter)</code>
    * [new GeoDistanceFilter(distanceValue, distanceUnit, geoJsonArry, termPath, [cache])](#new_GeoDistanceFilter_new)
* ~~[MissingFilter](#MissingFilter) ⇐ <code>[Filter](#Filter)</code>~~
    * [new MissingFilter(field)](#new_MissingFilter_new)
* [NestedFilter](#NestedFilter) ⇐ <code>[Filter](#Filter)</code>
    * [new NestedFilter(path, filter)](#new_NestedFilter_new)
* [RangeFilter](#RangeFilter) ⇐ <code>[Filter](#Filter)</code>
    * [new RangeFilter(field)](#new_RangeFilter_new)
* [TermFilter](#TermFilter) ⇐ <code>[Filter](#Filter)</code>
    * [new TermFilter(fieldPath, value, [doNotNest])](#new_TermFilter_new)

## Functions

* [createNested()](#createNested)
* [getPath()](#getPath)

<a name="BoolFilter"></a>

## BoolFilter ⇐ <code>[Filter](#Filter)</code>
ElasticSearch Bool filter.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
**{@link**: http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-bool-filter.html|link}  
<a name="ElemMatchFilter"></a>

## ElemMatchFilter ⇐ <code>[Filter](#Filter)</code>
Abstraction that mimics mongoDB's $elemMatch.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="Filter"></a>

## Filter
Base filter class.Placeholder.

**Kind**: global class  
<a name="GeoBoundingBoxFilter"></a>

## GeoBoundingBoxFilter ⇐ <code>[Filter](#Filter)</code>
ElasticSearch geo bounding box filter.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
**Todo**

- [ ] implement base filter with cache controlNote: lon before lat, to match GeoJson spec.If you have 2 points [Southwest, Northeast], pass lon1, lat1, lon2, lat2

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

## GeoDistanceFilter ⇐ <code>[Filter](#Filter)</code>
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

## ~~MissingFilter ⇐ <code>[Filter](#Filter)</code>~~
***Deprecated***

Elasticsearch Missing filter

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="new_MissingFilter_new"></a>

### new MissingFilter(field)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Field for missing filter. |

<a name="NestedFilter"></a>

## NestedFilter ⇐ <code>[Filter](#Filter)</code>
Elasticsearch Nested filter.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="new_NestedFilter_new"></a>

### new NestedFilter(path, filter)

| Param | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | Nest path for document to filter. |
| filter | <code>[Filter](#Filter)</code> | Elastic filter instance to filter on the path. |

<a name="RangeFilter"></a>

## RangeFilter ⇐ <code>[Filter](#Filter)</code>
ElasticSearch Range filter.

**Kind**: global class  
**Extends:** <code>[Filter](#Filter)</code>  
<a name="new_RangeFilter_new"></a>

### new RangeFilter(field)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Name of field to filter. |

<a name="TermFilter"></a>

## TermFilter ⇐ <code>[Filter](#Filter)</code>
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

<a name="createNested"></a>

## createNested()
This filter automatically becomes a Nested filter if it detects depth.

**Kind**: global function  
<a name="getPath"></a>

## getPath()
Gets the path to the parent object of the desired property.EX: 'w.x.y.z' returns 'w.x.y' as a string.

**Kind**: global function  

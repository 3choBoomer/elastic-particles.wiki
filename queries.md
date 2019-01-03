## Classes

* [BoolQuery](#BoolQuery)
    * [.setBoost(boostFactor)](#BoolQuery+setBoost)
* [ExistsQuery](#ExistsQuery)
    * [new ExistsQuery(fieldName)](#new_ExistsQuery_new)
* [MatchQuery](#MatchQuery)
    * [new MatchQuery(field, query, operator)](#new_MatchQuery_new)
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

<a name="BoolQuery"></a>

## BoolQuery
ElasticSearch boolean query.[http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-bool-query.html](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-bool-query.html)

**Kind**: global class  
<a name="BoolQuery+setBoost"></a>

### boolQuery.setBoost(boostFactor)
Set query boost.

**Kind**: instance method of <code>[BoolQuery](#BoolQuery)</code>  

| Param | Type | Description |
| --- | --- | --- |
| boostFactor | <code>number</code> | Number, string representation                             of number, or undefined to unset. |

<a name="ExistsQuery"></a>

## ExistsQuery
Elastic Exists query

**Kind**: global class  
<a name="new_ExistsQuery_new"></a>

### new ExistsQuery(fieldName)

| Param | Type | Description |
| --- | --- | --- |
| fieldName | <code>string</code> | Name of Field that must exist. |

<a name="MatchQuery"></a>

## MatchQuery
Elastic Match query

**Kind**: global class  
<a name="new_MatchQuery_new"></a>

### new MatchQuery(field, query, operator)

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | Field to match against. |
| query | <code>string</code> | Query to match against. |
| operator | <code>string</code> | (optional) Operator to apply in match query. |

<a name="MultiMatchQuery"></a>

## MultiMatchQuery
Elastic match query allowing multiple fields.[http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-multi-match-query.html](http://www.elastic.co/guide/en/elasticsearch/reference/1.x/query-dsl-multi-match-query.html)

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
| query | <code>string</code> | Query to match against. |


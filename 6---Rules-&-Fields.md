# How to define a Field to extract and transform data
In **/data/domain.com** create a json file for e.g. **productDemo.json** (productDemo will be the rule names used in **url-filter.json** _"pipes"_)

There are some kind of fields definition described below.

[see also templates definition](https://github.com/scrapingless/scrapingless-parser/wiki/8---Templates)

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Basic field type](#basic-field-type)
- [Multiple field type](#Multiple-field-type)
- [Multiple by Tag field type](#multiple-by-tag-field-type)
- [Multiple by key/value field](#multiple-by-keyvalue-field)
- [SubField type](#SubField-type)

## Basic field type
The basic type define a simple field 

### Params:
**type**  
'basic' 

**name**  
The name of field   
Can be in the format parent/child (max 5 levels) like "head/pageTitle" or "parend/child1/child2/.."

```json
{
 "head":{
  "pageTitle": "..."
  }
}
```
**css**  
Array of css selectors.  
It's possible to define multiple selectors (if first was not find go to the next) in case of html dom variations.

- **selectors**: array of css selectors
- **returnType**: the type of value to extract from the node selected in the dom 
  - `<div class="demo" id="id1">this is a text</div>`
  - _text_: get node text (this is a text)
  - _html_: get (`<div class="demo" id="id1">this is a text</div>`)
  - _attribute_: get an attribute value (demo)
  - _count_: get count of nodes/object find by the selector
  - _static_: a static value
- **attributeTag**: the name of attribute to extract ("class") if type='attribute'
- **staticVal**: any value if type='static'
- **emptyVal**: any valye to assign if selectors fails
- **transform**: list of data [transformation](https://github.com/scrapingless/scrapingless-parser/wiki/7---Transform) to apply sequentially


Example:

```json
{
  {
    "type": "basic",
    "name": "FieldName",
    "css": {
      "returnType": "text",
      "selectors": ["#demo > div"]
    },
    "emptyVal": "if selectors fails assign this value",
    "transform": []
  }
}
```

## Multiple field type
The multiple field type has the same params of "basic type" but return all node/object found as array

for e.g. 
```html
<ul id="demo"><li>A</li><li>B</li><li>C</li><ul>
```

return [A,B,C]


```json
 {
        "type": "multiple",
        "name": "FieldName",
        "css": {
            "returnType": "text",            
            "selectors": ["#demo > li"]
        },
        "emptyVal": "if selectors fails assign this value",
        "transform": [
    
        ]
}
```

## Multiple by Tag field type
The type "multipleByTag" search in all nodes/object of selection and filter if an attribute exist with exceptions.  
Extract data as KEY/VALUE (sub-fields).

Has the same fields of "basic" type plus

- **css**:
  - _attributeTag_: define the "tag name" where is the value to extract (content)
  - _attributeTagKeys_: define valid "KEY" to find (name,property)
  - _returnType_: **must be** "attribute"
  - _exclude_: list of invalid keys (exclude if name="description")

```html
<meta name="title" content="Scrapingless">
<meta charset="utf-8">
```
result
```json
{
  "meta: {
     "title": "Scrapingless",
     "charset": "utf-8"
   }
}
```

For e.g "search in all 'meta' nodes the 'content' attribute where attribute ='name' or 'property' excluding some property keys

```json
{
   "name": "meta",            
    "type" : "multipleByTag",           
    "css":{
        "selectors": ["meta"],
        "returnType" : "attribute",
        "attributeTag" : "content",
        "attributeTagKeys" : ["name","property"],
        "exclude": ["keywords","description","base"]
    },
    "transform" : [  
    ]

}
```

## Multiple by key/value field
For each nodes found generate a key/value fields using a child selector.

Has the same fields of "basic" type plus

- **css**:
  - _keySelector_: the selector that define **key** if key/value for all child nodes
  - _valueSelector_: the selector that define **value** if key/value for all child nodes
  - _removeKeySpaces_: if true trim spaces to key ( " mykey " => "mykey")


Html Example:
```
<div id="detailBullets_feature_div">
 <ul>
   <li>
     <span>category<span>
     <span>fiction<span>
   <li>
   <li>
     <span>name<span>
     <span>demo<span>
   <li>
 </ul>
</div>
```
Result
```json
{
  "book":{
    "details":{
      "category": "finction",
      "name": "demo"
    }
  }
}

```

Configuration example:
```json
{
        "type": "multipleKeyVal",
        "name": "book/details",
        "css": {
            "returnType": "text",            
            "selectors": ["#detailBullets_feature_div > ul > li"],
            "keySelector" : "span > span:nth-child(1)",
            "valueSelector" : "span > span:nth-child(2)",
            "removeKeySpaces" : true
        },
        "emptyVal": "",
        "transform": [
       
        ]
}
```

## SubField type
For each nodes found by selector define a custom child node using "basic type" params

Example:  
For each tag "h2" create a child "txt" and "class"
```json
{
 "h2":{
   "txt": "text",
   "class": "myclass"
  }
}

```

Configuration example:
```json
{
        "name" : "h2",
        "type": "subFields",
         "css": {
            "returnType": "text",
            "attributeTag": "",
            "selectors": ["h2"]
        },
        "fields": [{
                "name": "txt",
                "css": {
                    "returnType": "text",
                    "attributeTag": ""
                },
                "emptyVal": "if selectors fails assign this value",
                "transform": []
            },
            {
                "name": "class",
                "css": {
                    "returnType": "attribute",
                    "attributeTag": "class"
                },
                "emptyVal": "if selectors fails assign this value",
                "transform": []
            }
        ]
}
```

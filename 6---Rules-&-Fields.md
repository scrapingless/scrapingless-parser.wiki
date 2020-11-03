# How to define a Field to extract and transform data
In /data/example.com create a json file for e.g. productDemo.json

## Basic field type
The basic type define a simple field 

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
The multiple field type has the same configuration of "basic" but return all node/object found by selector as array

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
Extract data as KEY/VALUE subfield

Has the same fields of "basic" plus

- **css**:
  - _attributeTag_: define the "VALUE" where extract value (content")
  - _attributeTagKeys_: define valid "KEY" to find (name,property)
  - _returnType_: must be "attribute"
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

For e.g "search in all 'meta' nodes the 'content' attribute where attribute ='name' or 'property' excludes some property keys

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

## Multiple by key/val field t

## SubField field type


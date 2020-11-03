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

## Multiple by Tag field type

## Multiple by key/val field t

## SubField field type


# Templates
- [Table of Contents](#table-of-contents)
- [Description](#Description)
- [Field templates](#Field-templates)
- [Transformation templates](#Transformation-templates)

## Description
To simplify the definition of configuration and write less it's possible to use **templates**.  
Templates are defined per domain.

Under the directory structure "templates" of a specific domain there are 2 fils:

- **example.com/templates/fields.json**: defines templates for field extraction
- **example.com/templates/transform.json**: defines templates for data transformations

## Field templates
- A field template must have a name (for e.g "myFirstTemplate") that use a field definition ([see documentation](https://github.com/scrapingless/scrapingless-parser/wiki/6---Rules-&-Fields))
- A field template can use **transformation** templates 

```json
{
    "myFirstTemplate": {
        "type": "basic",       
        "css": {
          "returnType": "text"
        },
        "emptyVal": "",
        "transform": [
          "removeReturn"        
        ]
    }
}
```

This "template" can be used in a ["rule definition"](https://github.com/scrapingless/scrapingless-parser/wiki/6---Rules-&-Fields)
- All "field" of the template can be overrides inside the rule definition

A complete rule **with** template look like that:
```json
{
 
  "data": [
    {
      "name": "book/title",
      "selectors": ["#productTitle"],
      "type": "basic",       
        "css": {
          "returnType": "text"
        },
        "emptyVal": "",
        "transform": [
          "removeReturn"        
        ]      
    },
    {
      "name": "book/price",
      "selectors": ["#newBuyBoxPrice", "#price"],
      "type": "basic",       
        "css": {
          "returnType": "text"
        },
        "emptyVal": "",
        "transform": [
          "removeReturn"        
        ]      
    }
}
```

A complete rule **without** template look like that:
```json
{
 
  "data": [
    {
      "type": "myFirstTemplate",
      "name": "book/title",
      "selectors": ["#productTitle"]      
    },
    {
      "type": "myFirstTemplate",
      "name": "book/price",
      "selectors": ["#newBuyBoxPrice", "#price"]      
    }
}
```

## Transformation templates
Transformation template works like fields templates 
- A transformation template must have a name (for e.g "removeReturn") 
- A transformation template can be used by a field definition or by a field template definition

[see transformation documentation](https://github.com/scrapingless/scrapingless-parser/wiki/7---Transform)

```json
{
    "removeReturn": {
      "rule": "regexReplace",
      "regexRules": ["\\\n+/gi"],
      "type": "replace",
      "replaceVal": "",
      "onerror": {
        "customVal": "",
        "type": "customVal"
      }
    }
}
```

Usage in a field definition example
```json
{
 
  "data": [
    {
      "name": "book/title",
      "selectors": ["#productTitle"],
      "type": "basic",       
        "css": {
          "returnType": "text"
        },
        "emptyVal": "",
        "transform": [
          "removeReturn"        
        ]      
    }
}
```
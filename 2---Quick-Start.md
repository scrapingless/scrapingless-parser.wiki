# QuickStart

## Table of Contents

- [Table of Contents](#table-of-contents)
- [Start docker](#1-start-scrapingless-parser-docker)
- [Directory Structure](#2-directory-structure)
- [URL-FILTER](#3-URL-FILTER)
- [Rule Define](#4-rule-define)

## 1. Start scrapingless-parser docker

```bash  
docker run -d -p 8080:3000 -v /my/own/data:/data scrapingless/scrapingless-parser:latest
```
To load all your configuration mount over /data your local directory (/my/own/data).  
[Got to Directory Structure](#2-directory-structure)

## 2 Execute a data extraction (Example using javascript + axios)

1. Get html of Harry-Potter-Sorcerers-Stone from Amazon
2. Run a specific rule "bookDemo" that extract fields from amazon as Json. 

```js 
var axios = require('axios');
var url = "http://www.amazon.com/Harry-Potter-Sorcerers-Stone-MinaLima/dp/1338596705";
var parseUrl = "http://localhost:8080/parse/direct?ruleName=bookDemo&version=0.1&url=" + url;


axios.get(url, {
  headers: {
    Referer: 'http://www.amazon.com',
    'X-Requested-With': 'XMLHttpRequest'
  }
}).then(function (response) {

    axios.post(
        parseUrl,
        response.data,
        {
            headers: {                 
                'Content-Type' : 'text/plain' 
            }
        }).then(function(res){
            console.log(res.data);
        });
    
  });
```

Example output
```json
{
    "book": {
        "title": "Harry Potter and the Sorcerer's Stone: MinaLima Edition (Harry Potter, Book 1) (1)",
        "price": "$23.98",
        "availability": "In Stock",
        "authors2": [
            "J.K. Rowling",
            "J. K. Rowling",
            "Minalima Design"
        ],
        "ratingsNumber": 90,
        "authorAbout": "J.K. Rowling is best known as the author of the seven Harry Potter books...",
        "details": {
            "LexileMeasure:": "880L",
            "GradeLevel:": "3 - 7",
            "ItemWeight:": "2.4 pounds",
            "Hardcover:": "368 pages",
            "ISBN-10:": "1338596705",
            "ISBN-13:": "978-1338596700",
            "ProductDimensions:": "6.5 x 1.7 x 9.4 inches",
            "Publisher:": "Scholastic Inc.; Illustrated edition (October 20, 2020)",
            "Language::": "English",
            "Readinglevel:": "8 and up"
        },
        "reviews": {
            "reviewer1": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt...",
            "reviewer2": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt...",
            "reviewer3": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt...",
            "reviewer4": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt...",
            "...": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt...",
    },
    "head": {
        "pageTitle": "Harry Potter and the Sorcerer's Stone",
        "description": "Harry Potter and the Sorcerer's Stone: MinaLima Edition (Harry Potter, Book 1) (1) [Rowling, J.K., Rowling, J. K., Minalima Design] on Amazon.com. ...",
        "canonical": "https://www.amazon.com/Harry-Potter-Sorcerers-Stone-MinaLima/dp/1338596705",
        "keywords": "harry potter books"
    },
    "meta": {
        "title": "Harry Potter and the Sorcerer's Stone: MinaLima Edition (Harry Potter, Book 1) (1): Rowling, J.K., Rowling, J. K., Minalima Design: 9781338596700: Amazon.com: Books"
    }
}
```


## 2 Directory Structure

How to create a directory structure for example.com

- **/data**
  - /**example.com/**  _(*mandatory)(The name of directory **MUST** be equal to site domain without www or subdomains)_
    - /**url-filter.json**  
      - _(*mandatory)(the url-filter.json define a "pipe" for this domain which contains rules to apply by specific sets of  url)_
    - /**exampleProduct.json**  
      - _(*mandatory)(in example.com create all json files  that contains specific rules to extract)_
    - /**templates** (*mandatory) 
      - _(directory for fields and transformation templates)_
    - **/templates/fields.json** 
      - _(define field templates)_
    - **/templates/transform.json** 
      - _(define data transformation templates)_
  - **/data/_commons**/headBase.json 
      - _(you can also define some rules outside the domain directory for e.g. into _commons directory)_

or simple duplicate an existing structure as starting point (view code/data).

![Directory Structure](https://github.com/scrapingless/scrapingless-parser/blob/main/static/directoryStructure.png)

## 3 URL-FILTER
The url filter defines what rules to apply to a specific url (using Auto-Parse api) and the name of this set of rules (used by "Direct api")

- **urls**: (contains all configurations)
- **regexes**: list of regex that match a url (for auto-parse api). First rule find win.
- **pipes**: list of all "pipes" applicables to this domain/url match
- **default**: if true and there are 2 or more pipes "auto parse api" use this rule.
- **name**: the name of this pipe (used by direct API)
- **version**: the version of this pipe (used by direct API)
- **rules**: list of extraction rules to execute sequentially
 - **format**: directory/ruleFile (without .json extention)



```json
{
    "urls": [
        {            
            "regexes": [
                "example.com/products/(.*)$","example.com/productsNew/(.*)$",
            ],
            "pipes": [
                {
                    "version" : 2,
                    "name": "bookDemo",
                    "default": true,                    
                    "rules": [
                        "_commons/headBase",
                        "_commons/metaTagBasic",                       
                        "amazon.com/bookDemo"
                    ]
                },
                {
                    "version" : 1,
                    "name": "bookDemo",
                    "default": false,                    
                    "rules": [
                        "_commons/headBase",                      
                        "amazon.com/bookDemoOld"
                    ]
                }
            ]
        }
    ]
}
```

## 4. Rule define
Define the extraction rules you need

[See rules configuration settings](https://github.com/scrapingless/scrapingless-parser/wiki/6---Rules-&-Fields)

**Name format**  
"head/pageTitle" will be converted in a json parent/child

```json
{
 "head":{
  "pageTitle": "..."
  }
}
```

Example rule:


```json
{
    "data": [
        {
            "name": "head/pageTitle",
            "type" : "basic",            
            "css":{
                "selectors": ["title"],
                "returnType" : "text"
            },
            "transform" : [                
                {
                    "rule": "split",
                    "splitSeparator": ",",
                    "index": 1,
                    "onerror": {
                        "customVal": "99",
                        "type": "customVal"
                    },
                    "type": "getSingleIndex"
                },
                {
                    "rule" : "trim",
                    "type" : "both"
                }
                
            ]
        },
        {
            "name": "head/description",
            "type" : "basic",            
            "css":{
                "selectors": ["meta[name=\"description\"]"],
                "returnType" : "attribute",
                "attributeTag" : "content"
            },
            "transform" : [
               
                {
                    "rule" : "trim",
                    "type" : "both"
                }
            ]
        },
        {
            "name": "head/canonical",
            "type" : "basic",            
            "css":{
                "selectors": ["link[rel=\"canonical\"]"],
                "returnType" : "attribute",
                "attributeTag" : "href"
            },
            "transform" : [
               
                {
                    "rule" : "trim",
                    "type" : "both"
                }
            ]
        },
        {
            "name": "head/keywords",
            "type" : "basic",
            "css":{
                "selectors": ["meta[name=\"Keywords\"]","meta[name=\"keywords\"]"],
                "returnType" : "attribute",
                "attributeTag" : "content"
            },
            "transform" : [                
                {
                    "rule" : "trim",
                    "type" : "both",
                    "onerror": {
                        "type": "emptyArray"
                    }
                },
                {
                    "rule": "split",
                    "splitSeparator": ",",                   
                    "onerror": {
                        "type": "emptyArray"
                    }
                }
            ]
        
        }
    ]
}
```
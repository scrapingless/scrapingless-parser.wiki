# API

## Table of Contents

- [TEST RULES API](#TEST-RULES-API)
- [Automatic Parse](#Automatic-Parse)
- [Direct](#Direct)

## TEST RULES API
To run a simple test of your data you can use tools like [postman](https://www.postman.com) or use **TEST API**.  
**TEST API** load the HTML of any url and perform an extraction rule (doesn't use this as your production html loader).

> **/test/parse/auto?url=scrapingUrl** (see automatic parse API)  
> **/test/parse/direct?url=scrapingUrl&ruleName=myrule&version=1.0** (see direct API)   
> Method: HTTP GET or POST

It's equal to "Automatic" and "Direct" parse but **not require to send HTML or TEXT as body text/plain** to the router handler.  
See "Automatic" and "Direct" parse for all arguments.

## Automatic Parse
> **/parse/auto?url=scrapingUrl**  
Method: HTTP POST  
Content Type: text/plain

Automatic parser feature is able to run parsing/extraction using a default pipe of rules by domain and url without specify which configuration use.

Auto-parser API works on 3 levels.  

1. Identify domain or website (example.com)  
2. Identify applicable rules by url (if url match /products/product* apply these rules).
3. Execute each parse rules and join all fields & for each field apply data transformation.

**parameters**
- **Query parameters**:
  - url: the url of website used to find domain and rule to apply
- Body (text/plain)
  - must contain the HTML to parse

```js
var url = "https://example.com/products/product";
var html = http.get(url, function(res) {
  ...
}

var autoParseUrl = "https://scrapingless-parser:3000/parse/auto?url=" + url;

axios.post(autoParseUrl, {
    body: html
}).then(response =>
    console.log(response.data)
);
```

## Direct
> **/parse/direct?url=scrapingUrl&ruleName=myrule&version=1.0**  
Method: HTTP POST  
Content Type: text/plain


Direct API call a specific set of rule **"pipe"** about this domain.  

**parameters**
- **Query parameters**:
  - url: the url of website used to find domain and rule to apply
  - ruleName: the name of the rule (must exist in [url-filter.json](https://github.com/scrapingless/scrapingless-parser/wiki/5---Url-Filter) of the domain of the url)
  - version: the version of the rule 
- Body (text/plain)
  - must contain the HTML to parse


```js
var url = "https://example.com/products/product";
var html = http.get(url, function(res) {
  ...
}

var directParseUrl = "https://scrapingless-parser:3000/direct/ruleName=exampleProduct&version=1&url=" + url;

axios.post(directParseUrl, {
    body: html
}).then(response =>
    console.log(response.data)
);
```
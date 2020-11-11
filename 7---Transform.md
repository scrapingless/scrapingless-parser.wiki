# Data Transformation
"Trasformation rules" are applied to each field that has a trasformation (**transform array param**) rules defined.

[see also templates definition](https://github.com/scrapingless/scrapingless-parser/wiki/8---Templates)

```json
{
   "transform":[
      {
         "rule":"trim",
         "type":"both",
         "onerror":{
            "type":"customVal",
            "customVal":"demo"
         }
      }
   ]
}
```

There are some kind of transformation described below.

## Table of Contents
- [Table of Contents](#table-of-contents)
- [Append-Prepend](#Append-Prepend)
- [Boolean-Invert](#Boolean-Invert)
- [Calc](#Calc)
- [Case-Lower-Upper](#ase-Lower-Upper)
- [Checker](#Checker)
- [Date-Convert](#Date-Convert)
- [If-Rule](#If-Rule)
- [Percent-Convert](#Percent-Convert)
- [Regex-Replace](#Regex-Replace)
- [Split and convert to array](#Split-and-convert-to-array)
- [Trim](#Trim)
- [SubString](#SubString)
- [On-Error](#On-Error)


## Append-Prepend
Append/prepend a value to a field value.

### Parameters
- type: "append" or "prepend"
- valueType: 
  - **static**: append/prepend static value (from "value" param)
  - **fromField**: append/prepend the of of an other field (from "value" param)
  - **value**: custom value or fieldName

Configuration example:
```json
"appendPrepend" :{
    "type" : "append",
    "valueType": "static",
    "value" : "demo"
  }
```

## Boolean-Invert
If field type is boolean this rule invert the value

### Parameters
No param needed

Configuration example:
```json
"boolInvert":{

}
```

## Calc
If field value is a number it's possible to apply some kind of calculation.

### Parameters
- **argumentType**:
  - static: apply calculation using argument param (value +-*/ argument)
  - fromField: apply calculation using value of an other field (value +-*/ fieldX)
- **operator**: + - * /
- **argument**: custom number to apply calculation
- **fieldName**: field name to apply calculation

Configuration example:
```json
"calc":{
    "argumentType" : "static",
    "operator" : "*",
    "argument" : 5
}
```

## Case-Lower-Upper
Convert string to Upper/Lower case or capitalize

### Parameters
- **type**:
  - upper
  - lower
  - capitalize

Configuration example:
```json
"caseLowerUpper": {
  "type": "upper"
}
```

## Checker
Check the field value type and if check fails apply [On-Error](#On-Error)

### Parameters
- **type**: 
  - double
  - bool
  - date
  - empty

Configuration example:
```json
"checker":{
    "type": "empty",
    "onerror": {
      "customVal": "dummy",
      "type": "customVal"
    }
}
```

## DateConvert
Convert a date to a formatted date.

### Parameters
- **toFormat**: date format like "yyyy/mm/gg"

Configuration example:
```json
"dateConvert":{
    "toFormat": "yyyy/mm/gg",    
    "onerror": {
      "customVal": "",
      "type": "customVal"
    }
}
```

## If-Rule
If value match a condition apply a change. 

### Parameters
- **checkType**: the type of check to perform
  - _customVal_: if field value match a custom value
  - _fieldValue_: if field value match an other field value
- **caseInsensitive**: (true/false) if perform the match with case insensitive
- **type**: the condition type to apply
  - equal
  - notEqual
  - startWith
  - endsWith 
  - contains
  - notContains
  - emptyOrNull
  - notEmpty
  - enabledValues
- **checkCustomValues**: array of valid values (used if type = enabledValues) 
- **applyType**: the kind of value to apply if condition match
  - customVal
  - multipleValues
  - fieldValue
- **applyCustomVal**: if applyType=customVal and condition match apply this value
- **applyCustomValues**: (array of values) if applyType=multipleValues and condition match apply this values
- **fieldName**: if applyType=fieldValue and condition match apply the value of on other field

Example:
Value="this wiki is about scrapingLess api parser".  
This transformation check if value contains "scrapingless" (case insensitive) and if match return "I love scrapingless".

Configuration example:
```json
"ifRule": {
    "checkType": "customVal",
    "checkCustomVal" : "scrapingless",
    "type" : "contains",
    "caseInsensitive" : false,
    "applyType" : "customVal",
    "applyCustomVal" :"I love scrapingless" 
}
```

## PercentConvert
Perform percent calculation => **(field value*100)/maxValue**

### Parameters
- **maxValue**
- **appendPercentSimbol**: true/false

Example:  
If field value equal 33 (33*100)/50 = 66%

Configuration example:
```json
"percentConvert":{
    "maxValue": 50,
    "appendPercentSimbol": true
}
```

## Regex-Replace
Apply a regex/replace or a regex extraction

### Parameters
- **regexRule**: regex
- **type**: the type of action
  - match: extract from a field all "char" that match regexRule
  - replace: replace all values
  - matchByIndex: like "match" but return only specific index of the found values
  - replaceByField: like replace but replace the value using the value of an other field
- **matchJoinerSeparator**: append a separator in each value found (For e.g apply "\\a+\/gi" to 'Banana' with separator=| return a|a|a",
- **matchIndex**: array of indexes used to extract specific positions of values found
- **replaceVal**: the custom value to replace
- **fieldName**: the field name used to replace the value found


Configuration example:
```json
"regexReplace":{
   "example":"'Banana' > return a|a|a",
   "rule":"regexReplace",
   "regexRule":"\\d+\/gi",
   "type":"match",
   "matchJoinerSeparator":"|"
},
"regexReplace":{
   "example":"'Banana fruit apple cream' > return 'Banana and cream'",
   "rule":"regexReplace",
   "regexRule":"\\S*a+\\S*/gi",
   "type":"matchByIndex",
   "matchJoinerSeparator":" and ",
   "matchIndex":[0,2]
},
"regexReplace":{
   "example":"'Banana' > return Binini",
   "rule":"regexReplace",
   "regexRule":"\\d+\/gi",
   "type":"replace",
   "replaceVal":"i"
},
"regexReplace":{
   "example":"'Banana' > return Boknoknok (assuming FieldName = ok)",
   "rule":"replaceByField",
   "regexRule":"\\d+\/gi",
   "type":"replace",
   "replaceVal":"i",
   "fieldName":"FieldName"
}
```

## Split and convert to array
Split value and returns/merge values founds


### Parameters
- **type**: 
  - toArray: split and return an array
  - getSingleIndex: split and return specific index of array
  - joinMultipleIndexes: split and return some values and merge them
- **index**: the index to extract if type=getSingleIndex
- **multipleIndex**: the list of indexes to to extract if type=joinMultipleIndexes
- **joinSeparator**: the separator used to merge values if type=joinMultipleIndexes

Configuration example:
```json
{
"splitOrToArray":{
   "example":"A|B|C > return [A,B,C]",
   "splitSeparator":"|",
   "type":"toArray"
},
"splitOrToArray":{
   "example":"A|B|C > return C",
   "splitSeparator":"|",
   "type":"getSingleIndex", 
   "index": 3  
},
"splitOrToArray":{
   "example":"A|B|C|D|E > return A-C",
   "splitSeparator":"|",
   "type":"joinMultipleIndexes",
   "multipleIndex":[1,3],
   "joinSeparator": "-"
}
}
```
## Trim
Trim blank values left and right

### Parameters
- **type**:
  - both: trim left side and right side
  - left: trim left side
  - right: trim right side


Configuration example:
```json
```


## SubString
Perform a subString search

### Parameters
- findString: the string to search
- getType: 
  - **after**: return the portion of the string "after" first found value
  - **before**: return the portion of the string "before" first found value
  - **beforeFromEnd**: return the portion of the string "before" last found value
  - **afterFromEnd**: return the portion of the string "after" last found value

> Example: "{"totalEnrollmentCount":10000},{"id":123}
> Return: 10000

Configuration example:
```json
{
"rule": "subString",
"findString": "totalEnrollmentCount\":",
"getType": "after"
},
{
"rule": "subString",
"findString": "}",
"getType": "before"
},
```

## On-Error
On error is **special rule** and it's applicable to all "transformation rules" when the transformation fail.

### Parameters
- **type**: the type of action to perform if a rule fails
  - empty: return empty value=""
  - zero: return the zero value=0
  - original: return the original value before transformation
  - skip: return the original value before transformation
  - customVal: return a custom value defined in "customVal"
  - emptyArray: return empty array=[]
- **customVal**: the value to returns if type = customVal

Example:
This transformation fails because try to match indexes 4 and 5 that not exists.

Configuration example:
```json
"splitOrToArrayt": {
    "example": "A|B|C > return A",
    "rule": "split",    
    "type": "joinMultipleIndexes",
    "multipleIndex": [4,5],
    "onerror": {
      "customVal": "__error__",
      "type": "customVal"
    }
```

# Data Transformation
"Trasformation rules" are applied to each field that has a trasformation (**transform array param**) rules defined.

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
- [Split](#Split)
- [To-Array](#To-Array)
- [Trim](#Trim)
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

### Parameters

Configuration example:
```json
```

## Regex-Replace

### Parameters

Configuration example:
```json
```

## Split

### Parameters

Configuration example:
```json
```

## To-Array

### Parameters

Configuration example:
```json
```

## Trim

### Parameters

Configuration example:
```json
```

## On-Error

### Parameters

Configuration example:
```json
```

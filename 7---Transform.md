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
- [Boolean Invert](#Boolean Invert)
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
## Boolean Invert
## Calc
## Case-Lower-Upper
## Checker
## DateConvert
## If-Rule
## PercentConvert
## Regex-Replace
## Split
## To-Array
## Trim
## On-Error
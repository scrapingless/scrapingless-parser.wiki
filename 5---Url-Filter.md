# URL FILTER
The url-filter.json is the **main** configuration file for each domain and define "pipes" of rules to apply and how to apply them with auto-parse API.

```bash
../data/example.com/url.filter.json
```


## **With AUTOPARSE**

If url match "example.com/product/(.*)$" then run sequentially all rules defined

## **With DIRECT**
You can invoke a "pipe" (or a set of rules) by name+version of this domain ( ...?ruleName=productDemo&version=0.1 )

## Parameters
- **urls**: array of rules to apply. The first rule found for current "url" will be applied.
  - **regexes**: list of regex expression used to match passed "url". If match, "pipes" will be applied.
  - **pipes**: list of rules
    - _name_: the name of this rule
    - _version_: the version
    - _default_: in case of multiple pipes definition if "true" will be used with automatic-parse API
    - **_rules_**: list of extraction rules to execute sequentially
      - format: domain/ruleName

```json
{
    "urls": [
        {
            "regexes": [
                "example.com/product/(.*)$"
            ],
            "pipes": [
                {
                    "version" : 0.1,
                    "name": "productDemo",
                    "default": true,
                    "rules": [
                        "_commons/headBase",
                        "_commons/metaTagBasic",
                        "example.com/pruductDetails"
                    ]
                }
            ]
        }
    ]
}
```
# NEW DOMAIN
To add a new domain simple create a new folder to "data" directory.

### How to create a directory structure for example.com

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
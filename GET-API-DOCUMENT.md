# GET/STORAGE/CONTENTS
DESCRIPTION: To get the content for given storage for the tenant.
## HEADER PARAMETER
* AUTHORISATION: `String`, _Required_.

* LIST-TYPE: `String`, _Required_, should be of one character and `values are - "D" for returning Directories, "F" for files, "A" for all objects`.
* STORAGE CODE: `String`, _Required_.
* TENANT CODE: `String`, _Required_.

## RESPONSES 

* ### 200 - OK/SUCCESSFUL 

#### **schema** -  [schema for response 200](https://github.com/mayurijain-mj/API-documentation/wiki/schema)


#### **example**- [example of response 200](https://github.com/mayurijain-mj/API-documentation/wiki/example)


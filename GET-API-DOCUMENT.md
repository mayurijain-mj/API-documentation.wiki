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


#### **example**- 

`{`
 
 `"storageCode": "fd9bbaf107574474bfca6414707d6c5f",`
 
 `"storageTypeCode": "S3",`
 
 `"baseLocationURI": "xall.tnt.xyz.inv.base",`
 
 `"location": "\\",`
 
 `"contents": [`
 
   `{`
 
     `"name": "inv.jpeg",`
 
     `"type": "F"`
 
   `},`
 
   `{`
 
     `"name": "inv_sub",`
 
     `"type": "D"`
 
   `}`
 
 `]`

`}`
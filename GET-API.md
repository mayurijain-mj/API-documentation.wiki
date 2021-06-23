# GET/STORAGE/CONTENTS
> DESCRIPTION: To get content for given storage for the tenant.
## HEADER PARAMETER
> * AUTHORISATION: `String`, _Required_.
> * LIST-TYPE: `String`, _Required_, Should be of one character and `values are - "D" for returning Directories, "F" for files, "A" for all objects`.
> * STORAGE CODE: `String`, _Required_.
> * TENANT CODE: `String`, _Required_.

## RESPONSES 

* ### 200 -   `OK/SUCCESSFUL` 
> #### Description - returns 200 on successful operation of API request

> #### **Schema** - _**schema for response 200**_

***

`object{5}`

`StorageCode -  string, required`

`StorageTypeCode - string, required`

`baseLocation URI - string, required`

`content array[object] {4}`

`name -  string, required`

`type -  string, required`

`uri -  string, required`

`url -  string`







> #### **Example**- **json for response 200**

***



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

* ### 404 - `NOT FOUND`
> #### Description - request resource could not be found.

* ### 412 - `PRE CONDITION FAILED`
> #### Description - server does not meet one of the preconditions put by the requester on the request header fields.


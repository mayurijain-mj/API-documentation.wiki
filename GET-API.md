# GET/STORAGE/CONTENTS
> DESCRIPTION: To get the content for given storage for the tenant.
## HEADER PARAMETER
> * AUTHORISATION: `String`, _Required_.
> * LIST-TYPE: `String`, _Required_, should be of one character and `values are - "D" for returning Directories, "F" for files, "A" for all objects`.
> * STORAGE CODE: `String`, _Required_.
> * TENANT CODE: `String`, _Required_.

## RESPONSES 

* ### 200 -   `OK/SUCCESSFUL` 
> #### Description - returns 200 on successful operation of API request

> #### **Schema** - [schema for response 200](https://github.com/mayurijain-mj/API-documentation/wiki/schema-200)


> #### **Example**- [example for response 200](https://github.com/mayurijain-mj/API-documentation/wiki/example-200)

* ### 404 - `NOT FOUND`
> #### Description - request resource could not be found.

* ### 412 - `PRE CONDITION FAILED`
> #### Description - server does not meet one of the preconditions put by the requester on the request header fields.


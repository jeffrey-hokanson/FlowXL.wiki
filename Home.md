Welcome to the FlowXL wiki!

# API #

All API calls are namespaced to `/api/1/`.

All API calls have the following headers:
* `Content-Type: application/json`


## Job management ##

Jobs can be viewed, created, and manipulated.

### GET /jobs/*int:job_id* ###

Function users to get the details of a job with integer ID *job_id*.

```json
{
    "status" : "running | queued | errored",
    "files" : [ "file1.bbq",
                "file2.wtf"
              ],
    "columns" : [
                   { "name": "col1", "files" : [ "file1.bbq", "file2.wtf" ] },
                   { "name": "col2", "files" : [ "file2.wtf" ] },
                   { "name": "col3", "files" : [ "file1.bbq" ] }
                ],
    "active" : {"col1": true, "col2": false}
}
```
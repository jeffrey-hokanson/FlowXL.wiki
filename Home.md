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
    "markers" : [
                   { "name": "CD45", "files" : [ "file1.bbq", "file2.wtf" ] },
                   { "name": "CD12b", "files" : [ "file2.wtf" ] },
                   { "name": "CD8a", "files" : [ "file1.bbq" ] }
                ],
    "active" : {"CD45": true, "CD12b": false, "CD8a": false}
}
```

### PUT /jobs/*int:job_id*/active ###
Updates the set of active markers in `job_id`.
```json
{"CD45": true, "CD12b": false, "CD8a": false}
```


### GET /jobs/*int:job_id*/subscribe ###
Information communicated from the server to the client.

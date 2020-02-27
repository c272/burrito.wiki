An API schema in Burrito follows the following general form:
```json
{
  "name": "ProjectName",
  "root": "https://root.url/",
  "sections": [
    {
       "name": "SectionName",
       "routes": [ ... ]
    }
  ]
}
```

## `GET` and `POST`
The schema is made up of a list of sections, each of which will be generated into a separate class with its own API methods. Within these sections are the routes that the methods should be based on. Route objects can be more complex, and the most basic form of `GET` route is formatted like so:
```json
{
  "route": "relative/url",
  "type": "GET",
  "returns": "ReceivedDataClassName"
}
```
You must always include a relative URL, type of method (either `GET` or `POST`) and what the received data should be called. If you're doing a `POST` route, the object is required to have the following properties:
```
{
  "route": "relative/url",
  "type": "POST",
  "sends": "SentDataName",
  "data": { ... },
  "returns": "ReceivedDataClassName"
}
```
The new "sends" property defines the name of the class for data that's sent, and some valid example `POST` data must be included in the "`data`" field to derive a class from.



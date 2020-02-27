An API schema in Burrito follows the following general form:
```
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

## URL Parameters
Sometimes, for API routes, the user will need to define part of the route URL at runtime. This can be specified in the API schema by using **route variables**, which are denoted by enclosing the variable in two curly braces (`{name}`). Be aware that when you do this you must also add a "`validroute`" parameter to your route object to give the generator a valid path to grab data from.

Below is a modified example from the [DnD5e example project](https://github.com/c272/dnd5e-cs):
```
{
  "route": "skills?name={name}",
  "validroute": "skills",
  "type": "GET",
  "returns": "SkillSearchResults"
}
```

## Extra Parameters
You can include extra information that was not explained above in your routes. Below is a comprehensive table of all properties that can be added to a route object.

| Name  | Type | Example | Usage |
| ------------- | ------------- | ------------- | ------------- |
| `method`  | string | "GetExample" | Defines the name of the **synchronous** API method when generated in Burrito. Asynchronous methods use this name, with "Async" appended. |
| `type`  | HTTP method type (as string) | "GET" or "POST" | Defines the type of HTTP method this API route uses. (**required**) |
| `data` | object | `{ "name": "X" }` | Defines example data to send when using a `POST` method type. (**required when using POST**) |
| `route` | string | "/spells" | Defines the relative route that this API calls (**required**). |
| `validroute` | string | "/spells/acid-arrow" | Defines a valid route to call when templates are used in the route. (**required with route variables**) |
| `returns` | string | "Spell" | Defines the name of the type derived from the returned data. (**required**) |
| `sends` | string | "SpellName" | Defines the name of the data sent to the route. (**required with POST**) |
| `async` | bool | `false` | Defines whether this route generates an asynchronous method or a synchronous method (both can be generated at once using `-aas` and setting this property to `true`). |
| `desc` | string | "Gets information on the spell with the given name." | Description of what this route does, used as XML summaries for the generated C# methods. |
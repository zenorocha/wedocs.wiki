# Custom APIs

In Launchpad you can create apps, each composed of one or more services. A service exposes a REST interface that can be described by the service's API. We provide easy and powerful ways for you to describe and configure your APIs, so you can do more with less code.

## Understand api.json

The main configuration of any app is the `api.json` file. You can generate an `api.json` file quickly from the [Launchpad Dashboard](http://liferay.io/dashboard/login/signin). This file consists of a list of configurations, such as:

```json
[{
  "path": null,
  "method": ["GET", "POST", "PUT", "PATCH", "DELETE"],
  "handler": null,
  "title": null,
  "description": null,
  "auth": null,
  "parameters": null,
  "body": null,
  "visibility": true,
  "blocking": true
}]
```

The service will use these configurations to create a router for your service that will handle each request that matches the service path.

The order in which these APIs are described in your `api.json` is the same order your service will try to match and process your request. So, for example, if you define one API to describe your authorization logic for a path, and another to define a function to handle the request, you need to put them in the proper order inside the file. Now that you understand how the `api.json` file is processed, let's take a closer look at each of the configuration options.

#### Path Configuration

The `path` configuration is used by your service router to define which requests will be affected by this API definition. For example, a service named `myService`, in an app called `myApp`, would have the following base URL:

```json
http://liferay.io/myApp/myService
```

The path you map on the configuration only needs to specify the URL section that comes after the base URL. Using the example above, this would be the following configuration:

```js
[
  {
    "path": "/route1"
  },
  {
    "path": "/route2"
  }
]
```

```json
http://liferay.io/myApp/myService/route1
```

You can also create URLs with patterns to match the request URL:

```js
[
  {
    "path": "/sum/:first/:second"
  }
]
```

The path configuration also supports regular expressions:

```js
[
  {
    "path": "/sum/:first(\\d+)/:second(\\d+)"
  }
]
```
The example above will match any request with two numbers after `sum`. For instance it will match `/sum/123/456`, but not requests like `/sum/text` or `/sum/123/word`. The regular expression patterns allow you to filter the URLs, and name the extracted URL segment for future reference. 

You can also match the prefix of the request, using the wildcard:

```js
[
  {
    "path": "/api/*"
  }
]
```

The example above will match paths like `/api`, `/api/foo`, and so on.

Notice the path from two different APIs may overlap, or even be identical. In this case, your service will match the first API, in the order they're described in your `api.json`, and if this one doesn't handle the request, or explicitly calls `next` inside the handler, then it will match and execute the second one.

##### Data Paths

A path can also be mounted as a RESTful database. In order to properly represent a data path, we need to know which collection the path references. The magic `@` symbol indicates that the collection name follows. So remember, to enable data in your path, you just need to use the magic token `@`, followed by your collection name:

```js
[
  {
    "path": "@/collectionName/*"
  }
]
```

The configuration above creates a path `/collectionName` that represents the collection called `collectionName`. If you need to specify a base path for the data path, place it before the magic `@`:

```js
[
  {
    "path": "/basePath/@/collectionName/*"
  }
]
```

To access a collection resource, you can specify the resource ID on the URL: `/collectionName/:id`. For more information, see [Data Operations](http://liferay.io/learn/data-operations.html).

#### Method Configuration

The `method` works as a filter for requests that will be routed to this API definition, based on the HTTP method. By default, all HTTP requests are mapped to an API, but you can change it to any subset you need. Launchpad currently supports the following HTTP methods:

* `GET`
* `DELETE`
* `PATCH`
* `POST`
* `PUT`

#### Handler Configuration

The `handler` is a very important part of understanding how to extend Launchpad.

Handlers, when configured, can point to a function to receive the request and process it. Currently, handlers support Java or JavaScript, and can be synchronous or asynchronous.

```js
function handler(response) {
   // This is an asynchronous handler in JavaScript.
   response.end('Hello!');
}
```

```js
function handler() {
   // This is a synchronous handler in JavaScript.
   return 'Hello!';
}
```

Let's say we want to map a path `/hello` that prints "Hello!". First, you need to map the qualified name of the handler in the `api.json` file, e.g.:

##### JavaScript

```json
{
  "path": "/hello",
  "method": "GET",
  "handler": "com.liferay.SayHello#print"
}
```

To handle the request properly, you need to have the following folder structure and content:

```
└── js
    └── com
        └── liferay
            └── SayHello.js
```

```js
function print(response) {
   // process request
   response.end('Hello!');
}
```

##### Java

The process to map the qualified name of the handler is similar in Java:

```java
{
  "path": "/hello",
  "method": "GET",
  "handler": "com.liferay.SayHello#print"
}
```

```
└── java
    └── com
        └── liferay
            └── SayHello.java
```

```java
public void print(Response response) {
   // process request
   response.end("Hello!");
}
```

Imagine the handlers as route interceptors. When you have a path with a handler, it stops there. You can force it to continue the route matching by calling `request.next()`:

##### JavaScript

```js
function handler(request) {
  // Call the next matching route.
  request.next();
}
```

##### Java

```java
public void handler(Request request) {
  // Call the next matching route.
  request.next();
}
```

#### Title and Description Configuration

The `title` and `description` are optional configuration options that can be used as documentation for your API. To configure the `title` or `description` in your `api.json`, just enter the string values:

```json
{
   "path": "@/users",
   "title": "User collection",
   "description": "Service's user collection, that can be used to save and access user information."
}
```

#### Auth Configuration

The `auth` is an object that describes all criteria an authenticated user needs to meet in order to access this path. If the authorization of the request fails, the service may redirect the request to a registered login page (see [Authentication Configuration](http://liferay.io/learn/authentication.html#authentication-configuration) to know how to setup a login page for your app), or respond with `404 Not Found` to avoid giving the unauthorized user any information about your service.

The `auth` object has the following fields:

```json
{
  "auth": {
    "permissions": ["permission1", "permission2"],
    "roles": ["role1", "role2"],
    "validator": "$auth.id === 123"
  }
}
```

The `permissions` field list all permissions a user must have to be authorized. The permissions can be configured from the user permissions, or from any role that has this permission (see [Authentication Configuration](http://liferay.io/learn/authentication.html#authentication-configuration) to know how to define the roles' permissions for your app).

The `roles` field list all roles a user must have to be authorized. Note that even if the user has all permissions that defined a role in your app, he will not be granted access to this API if he doesn't have the role itself. For example, if you configure your app so the role `admin` has permissions `["read", "write"]`, a user will not be able to access your API without the role `admin`, even if he has both permissions separately.

The `validator` field enables you to describe any JavaScript expression to authorize the request. You can access any request data available in the scripting environment (see more about this below with API parameters).

#### Parameters Configuration

The `parameters` can be used to describe any parameter a request may receive. Parameters are loaded from:

+ url query
+ form url encoded
+ multipart form
+ json body

For example, take a look at the following request:

```bash
curl -X "POST" "http://liferay.io/app/service/hello?foo=bar" \
     --data-urlencode "key=1"
```

The request has the parameters `foo` and `key` with values `"bar"` and `1`, respectively. This also does the requests:

```bash
curl -X "POST" "http://liferay.io/app/service/hello?foo=bar" \
     --header "Content-Type: application/json" \
     --data "{\"key\":1}"
```

```bash
curl -X "GET" "http://liferay.io/app/service/hello?foo=bar&key=1"
```

Below is an example configuration for `parameters`:

```json
{
  "parameters": {
    "parameterName" : {
      "description": "Some description here.",
      "required": false,
      "type": "number",
      "validator": "$params.parameterName > 0",
      "value": null
    }
  }
}
```

The supported `type` values are the JSON types: string, number, boolean, array and object. The `required` flag indicates the parameter must be present in the request. The validator is a JavaScript expression that will be executed if a value is passed for this parameter. Note that the validator must return `true` for the request to be accepted. The `value` defines a value that will be injected in the received request (note that this is not a _default_ value. This value will always be injected, and will be accumulated to existing values in the request). If a request fails to comply to any of these specifications, a `400 Bad Request` will be returned with all errors for all parameters.

The validator script will be executed in an environment where several request and server data will be available. In this environment, there are several global variables available to you that can be used to validate the request parameter, body, or even to authorize the request. 

The global variables are:

+ `$auth`: the authenticated user of this request. If the request was not authenticated, it will be `null`.
+ `$config`: the raw JSON data stored in the service's `config.json` file.
+ `$session`: all stored session data. If the request had no session cookie, it will be an empty map for the new session created for this request.
+ `$params`: the request params as they were loaded from url query and request body. All query and form parameters will be strings here.
+ `$values`: the parsed request params, as they are used for parameter validation. All query and form parameters will be parsed to JSON values.
+ `$body`: the parsed request body.
+ `$data`: the data view for this request, if a data path is mounted in the API path, and the request path represents a key to access any data resource (collection, document or inner field from a document). It will be `null` otherwise.


#### Body Configuration

The `body` is a descriptor, similar to a parameter descriptor, with the exception of the `value` field, which can be used to describe and validate the request body. It can be useful when the body is not a form URL encoded, multipart form, or a JSON object, making it impossible to validate it with the `parameters` field. One example is to validate body data in a API, using the following configuration:

```json
{
  "body": {
    "description": "Prefixed body.",
    "type": "string",
    "required": false,
    "validator": "$body.startsWith($config.bodyPrefix)"
  }
}
```

#### Visibility Configuration

You can specify the visibility of your service at the API level. If you want to map a path that only internal services inside your app will be able to reach, you can set this flag to `false` in your API definition. By default it's set to `true`.

#### Blocking Configuration

This allows you to specify the kind of process your handler will execute in your API definition. If you are executing complex code, or performing any blocking IO request or function, it's best to set the `blocking` flag to `true`, so the server will allocate a special part of the resources to process this request, and leave your HTTP server available to receive new requests.

If your handler is light code that you want to execute really fast, you can set the `blocking` flag to `false` and let the server execute it as fast as it can, without allocating any special resource for it. You must tread lightly though, because you'll be consuming resources from your HTTP server, and possibly affecting new requests to your app. Only change this flag to `false` if you really know how it's going to affect your server. The default value for this flag is `true`.
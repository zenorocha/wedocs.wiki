# Building APIs

In Launchpad you can create apps, each composed of one or more services. A service exposes a REST interface that can be defined on an API. We provide easy and powerful ways for you to describe and configure your APIs, so you can do more with less code.

## 1. Method

A HTTP method works as a filter for requests that will be routed to this API definition. By default, only `GET` is mapped to an API, but you can change it to any subset you need. Launchpad currently supports the following HTTP methods:

* `GET`
* `POST`
* `PUT`
* `PATCH`
* `DELETE`

## 2. Endpoint

An endpoint is the path used by your service router to define which requests will be affected by this API definition. For example, a service named `myService`, in an app called `myApp`, would have the following base URL:

```
http://liferay.io/myApp/myService
```

There are many different combinations that you can do.

You can match the prefix of the request, using the wildcard:

```
/*
```

The example above will match paths like `/api`, `/api/foo`, and so on.

An endpoint can also be mounted as a RESTful database. In order to properly represent a data path, we need to know which collection the path references. The *Data* switcher indicates that the collection name follows. So remember, to enable data in your path, you just need to use the magic token `@`, followed by your collection name:

```
@/collectionName/*
```

The configuration above creates a path `/collectionName` that represents the collection called `collectionName`. If you need to specify a base path for the data path, place it before the magic `@`:

```js
[
  {
    "path": "/basePath/@/collectionName/*"
  }
]
```

To access a collection resource, you can specify the resource ID on the URL: `/collectionName/:id`.

You can create URLs with parameters to match the request URL:

```
/sum/:first/:second"
```

The endpoint configuration also supports regular expressions:

```
/sum/:first(\\d+)/:second(\\d+)"
```

The example above will match any request with two numbers after `sum`. For instance it will match `/sum/123/456`, but not requests like `/sum/text` or `/sum/123/word`. The regular expression patterns allow you to filter the URLs, and name the extracted URL segment for future reference. 

> Notice the endpoint from two different APIs may overlap, or even be identical. In this case, your service will match the first API, in the order they were created, and if this one doesn't handle the request, or explicitly calls `next` inside the handler, then it will match and execute the second one.

## 3. Parameters

## 4. Body

The body is a descriptor, similar to a parameter descriptor, with the exception of the `value` field, which can be used to describe and validate the request body. It can be useful when the body is not a form URL encoded, multipart form, or a JSON object, making it impossible to validate it with the `parameters` field. One example is to validate body data in a API, using the following validator:

```
$body.startsWith($config.bodyPrefix)
```

## 5. Handler

The handler is a very important part of understanding how to extend Launchpad.

This feature allows you to receive a request and process it. Currently, you can only write a handler using JavaScript, and they can be synchronous or asynchronous.

```js
function handler() {
   return 'Hello!'; // Synchronous
}
```

```js
function handler(response) {
   response.end('Hello!'); // Asynchronous
}
```

Imagine the handlers as route interceptors. When you have a path with a handler, it stops there. You can force it to continue the route matching by calling `request.next()`:

```js
function handler(request) {
  // Call the next matching route.
  request.next();
}
```

## 6. Authentication

The `auth` is an object that describes all criteria an authenticated user needs to meet in order to access this path. If the authorization of the request fails, the service may redirect the request to a registered login page (see [Authentication Configuration](http://liferay.io/learn/authentication.html#authentication-configuration) to know how to setup a login page for your app), or respond with `404 Not Found` to avoid giving the unauthorized user any information about your service.

The `permissions` field list all permissions a user must have to be authorized. The permissions can be configured from the user permissions, or from any role that has this permission (see [Authentication Configuration](http://liferay.io/learn/authentication.html#authentication-configuration) to know how to define the roles' permissions for your app).

The `roles` field list all roles a user must have to be authorized. Note that even if the user has all permissions that defined a role in your app, he will not be granted access to this API if he doesn't have the role itself. For example, if you configure your app so the role `admin` has permissions `["read", "write"]`, a user will not be able to access your API without the role `admin`, even if he has both permissions separately.

The `validator` field enables you to describe any JavaScript expression to authorize the request. You can access any request data available in the scripting environment (see more about this below with API parameters).

## 7. What's Next?

* Read the ["Understanding Data"](http://liferay.io/docs/understand-data.html) guide
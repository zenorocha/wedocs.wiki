# Building APIs

In Launchpad you can create apps, each composed of one or more services. A service exposes a REST interface that can be described by the service's API. We provide easy and powerful ways for you to describe and configure your APIs, so you can do more with less code.

## 1. Method

A HTTP method works as a filter for requests that will be routed to this API definition. By default, only `GET` is mapped to an API, but you can change it to any subset you need. Launchpad currently supports the following HTTP methods:

* `GET`
* `POST`
* `PUT`
* `PATCH`
* `DELETE`

## 2. Endpoint

## 3. Parameters

## 4. Body

## 5. Handler

The handler is a very important part of understanding how to extend Launchpad.

This feature allows you to receive a request and process it. Currently, you can only write a handler using JavaScript, and they can be synchronous or asynchronous.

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

Imagine the handlers as route interceptors. When you have a path with a handler, it stops there. You can force it to continue the route matching by calling `request.next()`:

```js
function handler(request) {
  // Call the next matching route.
  request.next();
}
```

## 6. Authentication
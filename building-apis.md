# Building APIs

In Launchpad you can create apps, each composed of one or more services. A service exposes a REST interface that can be described by the service's API. We provide easy and powerful ways for you to describe and configure your APIs, so you can do more with less code.

## Method

* `GET`
* `DELETE`
* `PATCH`
* `POST`
* `PUT`

## Endpoint

@, :id, /*

## Parameters

+ `$auth`: the authenticated user of this request. If the request was not authenticated, it will be `null`.
+ `$config`: the raw JSON data stored in the service's `config.json` file.
+ `$session`: all stored session data. If the request had no session cookie, it will be an empty map for the new session created for this request.
+ `$params`: the request params as they were loaded from url query and request body. All query and form parameters will be strings here.
+ `$values`: the parsed request params, as they are used for parameter validation. All query and form parameters will be parsed to JSON values.
+ `$body`: the parsed request body.
+ `$data`: the data view for this request, if a data path is mounted in the API path, and the request path represents a key to access any data resource (collection, document or inner field from a document). It will be `null` otherwise.

## Body
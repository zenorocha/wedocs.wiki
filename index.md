# Quickstart

Let's start from zero and build a RESTful API that stores and syncs data.

## 1. Request invitation

The first thing you need to do to get started with Launchpad is to [request an invitation](http://liferay.io/#invitation).

At this moment, Launchpad is only available to a restricted group of developers, but don't worry we're sending invites on a daily basis.

## 2. Create an API

Once you have an account, go to [Dashboard](http://liferay.io/dashboard/apps) and click *Create App*. Inside this app, look for *Add Service*. A service is a container which exposes your RESTful APIs.

On this example, you'll define a database to store and sync data using the *API Builder*. Select *GET* and *POST* in the *Method* section. This means you'll be able to read and write on this URL.

In the *Endpoint* field, type `@/*`. The `@` symbol enables data in your path and the `*` symbol indicates that any kind of data can be sent.

## 3. Connect to your API

In order to send and receive requests to and from Launchpad, you need to include the [API Client for JavaScript](https://github.com/launchpad-project/api.js). This library provides a secure and reliable communication channel with Launchpad.

```html
<script src="https://cdn.rawgit.com/launchpad-project/api.js/master/build/globals/api-min.js"></script>
```
## 4. Read & Write Data

Now, you can send any valid JSON object to Launchpad using `post()`.

```js
Launchpad
  .url('http://liferay.io/<YOUR-APP>/<YOUR-SERVICE>/')
  .post({
    "title": "Star Wars IV",
    "year": 1977
  })
  .then(function() {
    console.log('Data saved');
  });
```

To read data from your database, you can use `get()` with no arguments.

```js
Launchpad
  .url('http://liferay.io/<YOUR-APP>/<YOUR-SERVICE>/')
  .get()
  .then(function(response) {
    console.log(response.body());
  });
```

Calling `body()` on the response will give you access to a JSON object.

## 5. What's Next?

* Read "Building an API"
* Read "Understanding Data"
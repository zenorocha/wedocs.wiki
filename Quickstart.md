## 1. Request invitation

The first thing you need to do to get started with Launchpad is to [request an invite](http://liferay.io/#invitation).

At this moment, Launchpad is only available to a restricted group of developers, but don't worry we're sending invitations on a daily basis.

## 2. Create an API

Once you have an account, go to [Dashboard](http://liferay.io/dashboard/apps) and click *Create App*. Type a name and URL to identify it.

<img width="607" alt="screen shot 2015-10-29 at 8 35 38 am" src="https://cloud.githubusercontent.com/assets/398893/10823381/b43d08e2-7e18-11e5-835a-fce5b5f413b1.png">

Inside this app, look for *Add Service*. A service on Launchpad is a container which exposes your RESTful APIs.

Finally, you'll define a new API by using the *API Builder*. On this example, we'll create a database to store and sync data. Select *GET* and *POST* as

## 3. Connect to API

In order to send and receive requests to and from Launchpad, you need to include the [API Client for JavaScript](https://github.com/launchpad-project/api.js). This library provides a secure and reliable communication channel with Launchpad.

```html
<script src="https://cdn.rawgit.com/launchpad-project/api.js/master/build/globals/api-min.js"></script>
```
## 3. Read & Write Data

Now, you can send any valid JSON object to Launchpad using `post()`.

```js
Launchpad
  .url('http://liferay.io/<YOUR-APP>/<YOUR-SERVICE>/')
  .post({
    "title": "Star Wars",
    "year": 1977
  })
  .then(function() {
    console.log('Data saved');
  });
```

To read data from our database, you can use `get()` with no arguments.

```js
Launchpad
  .url('http://liferay.io/<YOUR-APP>/<YOUR-SERVICE>/')
  .get()
  .then(function(response) {
    console.log(response.body());
  });
```

Calling `body()` on the response will give you access to a JSON object.

## 4. What's Next?

* Read the Development Guide
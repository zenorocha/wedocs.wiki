## 1. Request invitation

The first thing you need to do to get started with Launchpad is to [request an invite](http://liferay.io/#invitation). At this moment, Launchpad is only available to a restricted group of developers, but don't worry we're sending invitations on a daily basis.

## 2. Create an API

Now that you have an account, go to [Dashboard](http://liferay.io/dashboard/apps) and click *Create App*. Type a name and URL to identify it.

Inside that app, let's click on *Add Service*. A service on Launchpad exposes a REST interface.

## 3. Connect to API

In order to connect your code to Launchpad's services, you need to include the [API Client for JavaScript](https://github.com/launchpad-project/api.js). This will provide a secure and reliable way to send/receive requests to/from Launchpad.

```html
<script src="https://cdn.rawgit.com/launchpad-project/api.js/master/build/globals/api-min.js"></script>
```
## 3. Read & Write Data

Once you have a reference to our database, you can send any valid JSON object using `post()`.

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

Calling `body()` on the response returned from the callback will give us access to a JSON object.
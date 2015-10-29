## 1. Request invitation

The first thing you need to do to get started with Launchpad is to [request an invite](http://liferay.io/#invitation).

At this moment, Launchpad is only available to a restricted group of developers, but don't worry we're sending invitations on a daily basis.

## 2. Create an API

Once you have an account, go to [Dashboard](http://liferay.io/dashboard/apps) and click *Create App*. Inside this app, look for *Add Service*. A service is a container which exposes your RESTful APIs.

On this example, you'll define a database to store and sync data using the *API Builder*. Select *GET* and *POST* in the *Method* section. This means you'll be able to read and write on this URL.

In the *Endpoint* field, type `@/*`. The `@` symbol enables data in your path and the `*` symbol indicates that any kind of data can be sent.

## 3. Connect to your API

In order to send and receive requests to and from Launchpad, you need to include the [API Client for JavaScript](https://github.com/launchpad-project/api.js). This library provides a secure and reliable communication channel with Launchpad.

```html
<script src="https://cdn.rawgit.com/launchpad-project/api.js/master/build/globals/api-min.js"></script>
```
## 3. Read & Write Data

Now, you can send data to Launchpad via URL encode or JSON object.

```bash
curl -X "POST" "http://liferay.io/<YOUR-APP>/<YOUR-SERVICE>/" \
     --data-urlencode "title=Star+Wars+IV" \
     --data-urlencode "year=1977"
```

To read data from your database, is as simple as getting a URL.

```bash
curl -X "GET" "http://liferay.io/<YOUR-APP>/<YOUR-SERVICE>/"
```

## 4. What's Next?

* Read the Development Guide
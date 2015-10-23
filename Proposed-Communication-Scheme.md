
#Frontend and backend communication for Firefly

For this hardware diagnostic tool, we would like to include to use some of the features might be computationally heavy and rely on the raw data rather than data of rendered pixels. These operations are best done from the backend, and I propose the following communication.

The followings are the example of communication:
1. for certain region, compute the average pixel value
2. compute the variance of certain region pixel value

For thoses communication, the proposed scheme strives to achieve the following goal

1.  minimise bandwidth of communication
2.  be consistent
3.  maximise the user interactivity

We plan to use [JSON](http://www.json.org/) as data-change format. And [RESTful API](https://en.wikipedia.org/wiki/Representational_state_transfer) as the interface.

Example API

URL: `/api/average-pixel-value`

Request parameter will be json
```javascript
{
	"region": {
		// geojson at this moment
		// longitude -> x
		// latitude -> y
		"geometry": {
			"type": "Polygon",
			"coordinates": [[0, 0], [0, 2000], [2000, 520], [0, 520], [0,0]] // in this case a rectangle
		}
	},
}
```
So, an example request will look like this
```
/api/average-pixel-value?json=%7B%22region%22%3A%7B%22geometry%22%3A%7B%22coordinates%22%3A%5B%5B0%2C0%5D%2C%5B1000%2C0%5D%2C%5B10%2C1000%5D%2C%5B0%2C1000%5D%2C%5B0%2C0%5D%5D%7D%7D%7D
```
Where if you reverse the escaped characters, you will get
```
{"region":{"geometry":{"coordinates":[[0,0],[1000,0],[10,1000],[0,1000],[0,0]]}}}
```

Server response for success
```javascript
200 OK
{
	"value": 123,
	"total_pixel": 130000,
}
```

And the convention for the api is open to discussion.

1. use `/api/<command>` and `<command>` indicates the name of the operation
2. Put parameter into the `request.args['json']` 
3.  a lot of command might need to specify the region, it should be inside the region. And how region should be specified is not decided yet. It depends on the region that we could specified. I have suggestions that we use [`geojson`](http://geojson.org/). However, though it is general enough for most of the region, it lacks representation of circular shape, and the conversion from longitude and  latitude to pixel position remains to be discussed. Thus, the representation of the region is open to discussion.
4. For attributes that requires more than one word, we could use `_` for separation. Other suggestions are welcome.


### Consideration and concerns

Since online there would be __same origion policy__, it is also possible to consider [jsonp](https://en.wikipedia.org/wiki/JSONP) in the future.



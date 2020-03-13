There is a lot of ways to create http request in react, one of the most popular are:
> Axios,  fetch,  XMLHTTPRequest, Ajax

  Depending on your situation, you can choose one of these or the one that feels most comfortable.
  In this case we're going to use **Fetch**
  *If you’ve been used Angular, **Fetch structure** is very similar to $http from angularjs*
  
  **But why fetch?**
in my case i decided to use fetch because i don't need a third party library like axios, improving the application size

#### GET Requests using Fetch
To create a simple GET request using fetch, we use the following code
```
// start the http request
fetch("https://jsonplaceholder.typicode.com/posts")
.then(async response  => {

	// gets backend response
	var  data = await  response.json();
	
	// Here is where you are going to do magic or whatever you need to do
	
}).catch(error  => { // Handling errors
	alert("An Error Occurred while the information was getting");
	console.log(error);
});
// End http request
```
 And that's it with that small code, now you are able to send requests.
 But maybe you need add more details to your request, like a headers or parameters. how i do that? Don't worry you can do that just doing the following

```
const requestOptions = {
	method: 'GET', // OR POST, PUT, DELETE
    headers: { 
	    'Content-Type': 'application/json',
        'Authorization': 'Bearer my-token',
        'My-Custom-Header': 'foobar'
     },     
     // Here is where your parameters Goes
     body: JSON.stringify({ title: 'React POST Request Example' })
    };
```
That works for all kind Request, POST, PUT, DELETE or GET. That is the cool part. Now your **Fetch** Request should bee some like:
```
// start the http request
fetch("URL",requestOptions )
.then(async response  => {

	// gets backend response
	var  data = await  response.json();
	
	// Here is where you are going to do magic or whatever you need to do
	
}).catch(error  => { // Handling errors
	alert("An Error Occurred while the information was getting");
	console.log(error);
});
// End http request
```
Now if you're interested on axios. i get some good refereces for you jus click [HERE](https://malcoded.com/posts/react-http-requests-axios/)

>you can find an functional example [Here](https://github.com/Neoceryx/ReactBasic/blob/CreatingHttpRequest/my-reactapp/src/index.js#L123)
Just lookout the **WeatherForecast** component in my-reactapp/src/index.js script
These example works whit local storage and also whit a weather forecast API from https://www.weatherbit.io

### References
[Make HTTP Requests](https://levelup.gitconnected.com/how-to-make-http-requests-with-fetch-api-be018730811f)

[HTTP GET Request Examples](https://jasonwatmore.com/post/2020/01/27/react-fetch-http-get-request-examples)

[HTTP POST Request Examples](https://jasonwatmore.com/post/2020/02/01/react-fetch-http-post-request-examples)


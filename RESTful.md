> ## Resources
* REST architecture treats every content as a **resource**. 
* **Resource** in REST is similar to **Object** in OOP or **Entity** in Database.
> ### Important points when design the format of RESTful Web Services
* **Understandability** — Both _Server_ and _Client_ should be understand each other
* **Completeness** — Format should be able to represent a resource completely
* **Linkability** — A resource can have a linkage to another

> ## Messages
* RESTful Web Services use HTTP Protocol as a medium to communicate between _client_ and _server_. 
* A _client_ sends a **_message_** in form of an HTTP _Request_ and _server_ responds in the form of HTTP _response_. This technique is called **Messaging**
* Messages contain _data_ and _metadata_
> ### HTTP Request
![HTTP Request](https://www.tutorialspoint.com/restful/images/http_request.jpg)
* **Verb** : indicates the HTTP Methods suck as GET, POST, PUT, DELETE,...
* **URI**: identifies the resource on _server_
* **HTTP Version** : indicates HTTP version, i.e HTTP v1.1
* **Request Header** : contains metadata for HTTP Request message as key-value pairs
* **Request Body** : message _content_ or _resource_ representation
> ### HTTP Response
![HTTP Response](https://www.tutorialspoint.com/restful/images/http_response.jpg)
* **Status/Response Code** : indicates the server _status_ for the request resource. i.e 404(not found), 200 (OK)
* **HTTP Version** : indicates HTTP version, i.e HTTP v1.1
* **Response Header** : contains metadata for HTTP Response message as key-value pairs
* **Response Body** : Response message _content_ or _resource_ representation

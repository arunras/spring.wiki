> # Resources
* REST architecture treats every content as a **resource**. 
* **Resource** in REST is similar to **Object** in OOP or **Entity** in Database.
> ### Important points when design the format of RESTful Web Services
* **Understandability** — Both _Server_ and _Client_ should be understand each other
* **Completeness** — Format should be able to represent a resource completely
* **Linkability** — A resource can have a linkage to another

> # Messages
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

> # Addressing
* **Addressing** refers to location a resource lying on the server. Each resource in REST architecture is identified by its **URI**
```
<protocol>://<service-name>/<ResourceType>/<ResourceID>
```
> ### Standard URI contructor
* **User Plural Noun** : to define resources. i.e users to identify users as a resource
* **Avoid using spaces** : use underscore (_) or hyphen (-) when using long resource name. i.e authorized_users
* **Use lowercase letters** : it's a good practice to keep url in lower case letters only, even though URI is case-insensitive
* **Maintain Backward Compatibility** : As Web Service is a public service, a URI once made public should always be available. In case, URI gets updated, redirect the older URI to a new URI using the HTTP Status code, 300.
* **Use HTTP Verb** : always use HTTP Verb like GET, POST, and DELETE to do operations on the resource. It's not good to use operations name in the URI.

> # Methods
* RESTful web service makes heavy uses of HTTP verbs to determine the operation to be carried out on the specified resource(s).

| HTTP Method    | GET                                                         |
|----------------|-------------------------------------------------------------|
| URI            | http://localhost:8080/UserManagement/rest/UserService/users |
| Operation      | Get list of users                                           |
| Operation Type | Read Only                                                   |

| HTTP Method    | DELETE                                                        |
|----------------|---------------------------------------------------------------|
| URI            | http://localhost:8080/UserManagement/rest/UserService/users/1 |
| Operation      | Delete User with Id 1                                         |
| Operation Type | Idempotent                                                    |

* **GET** operations are read only and are safe.

* **PUT** and **DELETE** operations are idempotent means their result will always same no matter how many times these operations are invoked.

* **PUT** and **POST** operation are nearly same with the difference lying only in the result where PUT operation is idempotent and POST operation can cause different result.

> # Caching
* **Caching** refers to storing the _server_ response in the _client_ itself, so that a client need not make a server request for the same resource again and again.

* **Server response for client's caching configuration**

| Sr.No. | Header & Description                                                          |
|--------|-------------------------------------------------------------------------------|
| 1      | **Date :** Date and Time of the resource when it was created.                 |
| 2      | **Last Modified :** Date and Time of the resource when it was last modified.  |
| 3      | **Cache-Control :** Primary header to control caching.                        |
| 4      | **Expires :** Expiration date and time of caching.                            |
| 5      | **Age :** Duration in seconds from when resource was fetched from the server. |

* **Cache-Control Header**

| Sr.No. | Directive & Description                                                                                                       |
|--------|-------------------------------------------------------------------------------------------------------------------------------|
| 1      | **Public :** Indicates that resource is cacheable by any component.                                                           |
| 2      | **Private :** Indicates that resource is cacheable only by the client and the server, no intermediary can cache the resource. |
| 3      | **no-cache/no-store :** Indicates that a resource is not cacheable.                                                           |
| 4      | **max-age :** Indicates the caching is valid up to max-age in seconds. After this, client has to make another request.        |
| 5      | **must-revalidate :** Indication to server to revalidate resource if max-age has passed.                                      |

> # Security
* RESTful Web Services work with HTTP URL Paths, it is very important to safeguard a RESTful Web Service in the same manner as a website is secured.
> ### Best practices while designing a RESTful Web Service
* **Validation** : Validate all inputs on the server. Protect your server against SQL or NoSQL injection attacks.

* **Session Based Authentication** : Use session based authentication to authenticate a user whenever a request is made to a Web Service method.

* **No Sensitive Data in the URL** : Never use username, password or session token in a URL, these values should be passed to Web Service via the POST method.

* **Restriction on Method Execution** : Allow restricted use of methods like GET, POST and DELETE methods. The GET method should not be able to delete data.

* **Validate Malformed XML/JSON** : Check for well-formed input passed to a web service method.

* **Throw generic Error Messages** : A web service method should use HTTP error messages like 403 to show access forbidden, etc.

> # JAX-RS
* **JAX-RS** : stands for **JAVA API for RESTful Web Services**
* **JAX-RS** : is a JAVA based programming language API and specification to provide support for creating RESTful Web Services.
* **JAX-RS** : uses **annotations** available from Java SE 5 to simplify the development of JAVA based web services creation and deployment.
* It also provides supports for creating clients for RESTful Web Services.
> ### Specifications

| Sr.No. | Annotation & Description                                                                                                                          |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | **@Path** : Relative path of the resource class/method.                                                                                           |
| 2      | **@GET** : HTTP Get request, used to fetch resource.                                                                                              |
| 3      | **@PUT** : HTTP PUT request, used to create resource.                                                                                             |
| 4      | **@POST** : HTTP POST request, used to create/update resource.                                                                                    |
| 5      | **@DELETE** : HTTP DELETE request, used to delete resource.                                                                                       |
| 6      | **@HEAD** : HTTP HEAD request, used to get status of method availability.                                                                         |
| 7      | **@Produces** : States the HTTP Response generated by web service. For example, APPLICATION/XML, TEXT/HTML, APPLICATION/JSON etc.                 |
| 8      | **@Consumes** : States the HTTP Request type. For example, application/x-www-formurlencoded to accept form data in HTTP body during POST request. |
| 9      | **@PathParam** : Binds the parameter passed to the method to a value in path.                                                                     |
| 10     | **@QueryParam** : Binds the parameter passed to method to a query parameter in the path.                                                          |
| 11     | **@MatrixParam** : Binds the parameter passed to the method to a HTTP matrix parameter in path.                                                   |
| 12     | **@HeaderParam** : Binds the parameter passed to the method to a HTTP header.                                                                     |
| 13     | **@CookieParam** : Binds the parameter passed to the method to a Cookie.                                                                          |
| 14     | **@FormParam** : Binds the parameter passed to the method to a form value.                                                                        |
| 15     | **@DefaultValue** : Assigns a default value to a parameter passed to the method.                                                                  |
| 16     | **@Context** : Context of the resource. For example, HTTPRequest as a context.                                                                    |
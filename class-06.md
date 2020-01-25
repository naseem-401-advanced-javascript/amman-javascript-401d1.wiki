# HTTP
The Hyper Text Transfer Protocol (HTTP) is a stateless request-response application layer protocol. HTTP is used to build distributed, collaborative, hypermedia information systems. HTTP is the foundation for the world wide web. Applications built using HTTP subscribe to the client-server computing model. In the client-server computing model a host designed to provide a service is called a server. Clients are hosts that make requests to that service. The HTTP specification defines how requests and responses should be formatted, but not what a service should represent. HTTP is often associated with serving .html files but is also used to transfer images, videos, .json, .xml, binary executables, and much more.

## HTTP Requests
A HTTP/1.1 request is formatted in text and transferred using TCP. The first line of the request contains the METHOD, URL, and HTTP VERSION. The following lines are the request HEADERS. Each header is separated by a newline character. A header is a key value pair separated using a colon. Headers containing more than one value separate each value using a semicolon. The header section of the request is terminated with an empty line. An optional body follows the header section.

Safe methods should only be used for information retrieval and should not change the server state. Idempotent methods means if two identical requests are made they should get an identical response. Cacheable means the client should be able to cache the response.

## HTTP Response
A HTTP/1.1 response is also formatted in text and transferred using TCP. The first line of the response contains the HTTP VERSION, STATUS CODE, and STATUS MESSAGE. The following lines are the request headers and are formatted exactly the same way as the request headers. The header section of the request is terminated with an empty line. An optional body follows the header section.

## REST
REST is acronym for REpresentational State Transfer. In layman’s terms, is a means by which we can reference, manipulate, and transfer state. Rest uses a common set of methods (called “verbs”) to operate on the state of a resource (“noun”), generally using HTTP as the transfer protocol.

A “RESTful Endpoint” is a URI that identifies the resource. When addressed with a proper method, you are able to effect state. In normal terms, this means “Performing CRUD operations over HTTP”

RESTful Endpoint: http://api.server.com/api/v1/people

http:// - Protocol/Scheme
api.server.com - Domain or Server
/api/v1 - API Endpoint
/people - The resource (This identifies a collection: all people)
/people/12345 - A more specific resource: The person with id 12345

Generally speaking, RESTful endpoints deliver data in JSON format. The best practice is to supply a header with metadata and a collection of results

##  Documentation (Swagger)
The standard for documenting REST APIs is with a “live” documentation system: Open API (formerly “Swagger”)

Once generated, Swagger Docs present developers a way not only see how to use an API, but to actually use it. Yes, this is documentation that allows for live requests from with it.


### Generating your own Swagger Documentation
The swagger documentation service allows you to generate the swagger documentation simply by visiting your API and analyzing the output.

Visit and review the docs and overview at Swagger.io
Sign in to the Swagger Inspector
Visit your API, using all applicable REST endpoints and data
Note that on the right side, it’ll keep your history
Once you’ve gone through all of your routes, use the radio buttons select the routes you want to document
Click the “Create API Definition” button
Follow the instructions to import your new API documentation to Swagger Hub
You can leave it running there, or download the definition as .yml or .json and use it in your own project
Welcome to the StudyREST wiki!

REST (Representational State Transfer — «передача состояния представления») — архитектурный стиль взаимодействия компонентов распределённого приложения в сети, или другими словами - это стиль архитектуры программного обеспечения для построения распределенных масштабируемых веб-сервисов. Представляет собой согласованный набор ограничений, учитываемых при проектировании распределённой гипермедиа-системы. В определённых случаях это приводит к повышению производительности и упрощению архитектуры.
***
HTTP is a programming language-agnostic protocol that is designed to allow the exchange of documents (also called resources) between applications over the internet. 

The basic HTTP request contains an HTTP method and a resource’s path. 

The HTTP method indicates what is to be done with the resource identified by the path.

This first part of the request can be followed by a body containing the content of the resource that needs to be sent to the server to create, update, or replace a resource, for example. This content can be of any type: a JSON document, a text file, or a photo, for example.

The HTTP response returned by the server always contains a status code and explanatory reason phrase.

A basic REST API not only uses the HTTP protocol, it totally relies on it.

To let its consumers achieve their goals, a REST API allows them to manipulate resources identified by paths using standardized HTTP methods. 

A REST API call is nothing more than an HTTP call.
***
So, a REST API represents its goals using the HTTP protocol. Goals are transposed into resource and action pairs. Resources are identified by paths, and actions are represented by HTTP methods.
***
p.32
The API goals canvas:
- Whos — Where you list the API’s users (or profles)
- Whats — Where you list what these users can do
- Hows — Where you decompose each of the what’s into steps
- Inputs (source) — Where you list what is needed for each step and where it comes from (to spot missing whos, whats, or hows)
- Output (usage) — Where you list what is returned by each step and how it is used (to spot missing whos, whats, or hows)
- Goals — Where you explicitly and concisely reformulate each how + inputs +
outputs

The API goals canvas and its underlying questioning method help you envision who uses the API, what they can do with it, how they do it, what they need, and what they get in return. These are the fundamental pieces of information you need to design the programming interface representing the identifed goals.

Do not try to cover all use cases in one shot. Instead, focus on a small set of use cases.

REST APIs are based on the REST architectural style, which relies on solid foundations that are useful to know when designing any type of API.

The request is composed of the GET HTTP method and the /products/P123 path. The path is an address identifying a resource on the server; in this case, the P123 product in products . The HTTP method indicates what the consumer wants to do with this resource: GET means that they want to retrieve the resource.

The first part of the response is composed of the 200 HTTP status code and its OK reason phrase. The HTTP status code tells us how the processing of the request went. The second part of the response is called the response body. It contains the content of the resource identifed by the path in the request.

Basic principles of HTTP
HTTP is the foundation of communication for the World Wide Web. It is a programming language-agnostic protocol that is designed to allow the exchange of documents (also called resources) between applications over the internet.

A basic HTTP request contains an HTTP method and a resource’s path. The HTTP method indicates what is to be done with the resource identifed by the path. You have already seen two HTTP methods— GET to retrieve a resource and POST to send one. A basic REST API not only uses the HTTP protocol, it totally relies on it

To let its consumers achieve their goals, a REST API allows them to manipulate resources identified by paths using standardized HTTP methods. A resource is a functional concept. A REST API call is nothing more than an HTTP call.

So, REST API represents its goals using the HTTP protocol. Goals are transposed into resource and action pairs. Resources are identified by paths, and actions are represented by HTTP methods.

First, we have to identify resources (functional concepts) and their relationships (how they are organized). Then we have to identify for each resource the available actions and their parameters and returns. Once this is done, we can proceed to the actual HTTP programming interface design by creating resources paths and choosing HTTP methods to represent actions.

A REST API represents its goals through actions on resources. To identify an action, we take the goal’s main verb and link it to the resource to which it applies.

A REST resource’s path only needs to be unique.

When we add a product to the catalog resource identified by /products, we actually create a product resource using the provided product information. The HTTP method corresponding to the creation of a resource is POST .

The HTTP representation of search for products in catalog using a free query is GET /products?free-query={free query}. When we search for products, we want to retrieve them, so we have to use the GET HTTP method on the /products path. To only retrieve products matching some query, like a product name or partial description, we need to pass a parameter to this request. A GET HTTP request’s parameters are usually provided as query parameters in the path.

We want to retrieve the product resource identified by /products/{productId}, so we again use the GET HTTP method. The HTTP representation is therefore GET /products/{productId}. A GET resource always returns the resource corresponding to the provided path, so this action returns the content of this resource.

How do we represent delete product with the HTTP protocol? The HTTP representation of this goal is simply DELETE /products/{productId}.

Now can you guess what HTTP method we will use to update a product? There’s a trap here—​the HTTP representation of update product is PATCH /products/{productId}, not UPDATE /products/{productId}. The PATCH HTTP method can be used to partially update a resource.

The HTTP representation of replace product is PUT /products/{productId}. The PUT HTTP method can be used to totally replace an existing resource or to create a nonexisting one and provide its identifer.

So, the POST , GET , PUT , PATCH , and DELETE HTTP methods essentially map the basic CRUD functions (create, read, update, delete).

* POST (and PUT in creation) Create a customer, add a meal to a menu, order goods, start a timer, save a blog post,send a message to customer service, subscribe to a service, sign a contract, open a bank account, upload a photo, share a status on a social network, and so on.

* GET Read a customer, search for a French restaurant, find new friends, retrieve opened accounts for the last 3 months, download a signed contract, filter best selling books, select black-and-white photos, list friends, and so forth.

* PATCH/PUT Update a customer, replace goods in an order, switch plane seat, edit an order’s delivery method, change an order’s currency, modify a debit card limit, temporarily block a credit card, and so on.

* DELETE Delete a customer, cancel an order, close a case, terminate a process, stop a timer, and
so on.

If you really cannot find a resource and HTTP method pair to represent your action, you can use the default POST HTTP method as a last resort.

When choosing a property’s type, use only portable basic data types shared by programming languages, such as string, number, date, or boolean.






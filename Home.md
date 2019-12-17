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

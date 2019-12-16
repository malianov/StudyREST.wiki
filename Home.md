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

# World of Web Service

*By Sachin Dixit*

---

## Basics

<table>
<tr>
<td valign="top">

- Services
- Web Services
- Interface
- API
- Conway's Law
- SOA
- Service bus (ESB)
- Events hub
- EIP (Enterprise Integration Patterns)

*What is the definition of the above? And what is the difference?*

</td>
<td valign="top">

<img width="720" alt="Enterprise Integration Patterns overview" src="assets/images/slide-2-img1.png">

</td>
</tr>
</table>

## Basics Again

The OSI Model.

<img width="620" alt="OSI Model layers" src="assets/images/slide-3-img1.png">

## 2-Tier Architecture

<table>
<tr>
<td valign="top">

- **Client Tier**
  - The user interface and application programs are run on the client side
- **Data Tier**
  - Database server
- **Advantages**
  - Fast and easy to implement
  - Communication faster
  - Suitable where business rules/logic/operations are static
- **Disadvantages**
  - Performance degrades with scale
  - Data integrity issues due to race conditions

</td>
<td valign="top">

<img width="520" alt="2-tier architecture diagram" src="assets/images/slide-4-img1.jpg">

</td>
</tr>
</table>

## 3-Tier Architecture

<table>
<tr>
<td valign="top">

- **Presentation tier**
  - Represents the clients.
  - HTML, CSS, JavaScript (React/Angular/Vue)
- **Business/Application tier**
  - Acts as an intermediary for partially processed data, holds application logic.
  - Spring, .Net, JavaScript with NodeJs
- **Data tier**
  - Database server.
  - MySQL, MongoDB, SQLite, PostgreSQL

</td>
<td valign="top">

<img width="680" alt="3-tier architecture diagram" src="assets/images/slide-5-img1.jpg">

</td>
</tr>
</table>

## 3-Tier Architecture Continued

- **Advantages**
  - Scalability – each tier can scale horizontally
  - High degree of flexibility in deployment
  - Better performance – caching at presentation tier
  - Improved data integrity
  - Improved security
  - Makes use of distributed computing
- **Disadvantages**
  - Increased complexity of implementation
  - Increased teams and efforts
  - Complicated observability

## 3-Tier Architectures: Monolith vs Microservices

<img width="680" alt="Monolithic architecture vs Microservices architecture" src="assets/images/slide-7-img1.jpg">

## N-Tier Era

<table>
<tr>
<td valign="top">

- Logical Layers
- Physical Tiers
- Clustered Scalability
- VM compatible
- Mostly fast but entangled
- PM syndrome!

Credit: <https://docs.microsoft.com/en-us/azure/architecture/guide/architecture-styles/n-tier>

</td>
<td valign="top">

<img width="620" alt="N-tier logical layers and physical tiers" src="assets/images/slide-8-img1.png">

<img width="760" alt="N-tier deployment across DMZ, web, business and data tiers" src="assets/images/slide-8-img2.png">

</td>
</tr>
</table>

## What is SOAP?

- SOAP (Simple Object Access Protocol) is a lightweight protocol intended for exchanging structured information in a decentralized, distributed environment.
- SOAP uses XML technologies to define an extensible messaging framework, which provides a message construct that can be exchanged over a variety of underlying protocols.
- The framework has been designed to be independent of any particular programming model and other implementation-specific semantics.
- SOAP is a way for a program running in one operating system to communicate with a program running in either the same or a different operating system, using HTTP (or any other transport protocol) and XML.

## What is SOAP? Continued

- SOAP is interoperable: i.e. SOAP can be used over any transport protocol such as TCP, HTTP, SMTP.
- SOAP is independent: SOAP allows for any programming model and is not tied to RPC. SOAP defines a model for processing individual, one-way messages. SOAP also allows for any number of message exchange patterns (MEPs).

**One-Way Message:**

<img width="520" alt="One-way SOAP message from sender to receiver over any communications protocol" src="assets/images/slide-10-img1.png">

## What is SOAP? Continued

**Request/Response**

<img width="460" alt="SOAP request and response message exchange between sender and receiver" src="assets/images/slide-11-img1.png">

**SOAP Message Format** — a SOAP message consists of three parts:

1. **SOAP Envelope:** defines an overall framework for expressing *what* is in a message and *who* should deal with it.
2. **SOAP Header** (optional): the Header element is a generic container for control information.
3. **SOAP Body:** the Body element represents the message payload.

## What is SOAP? Continued

**SOAP in Code**

SOAP message embedded in an HTTP request:

```xml
<SOAP-ENV:Envelope
  xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"
  SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
  <SOAP-ENV:Body>
    <m:GetLastTradePrice xmlns:m="Some-URI">
      <symbol>DIS</symbol>
    </m:GetLastTradePrice>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

## What is SOAP? Continued

SOAP message embedded in an HTTP response:

```xml
<SOAP-ENV:Envelope
  xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"
  SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"/>
  <SOAP-ENV:Body>
    <m:GetLastTradePriceResponse xmlns:m="Some-URI">
      <Price>34.5</Price>
    </m:GetLastTradePriceResponse>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

## Why Spring Remoting?

- In some cases, we need to decompose a system into several processes, each taking responsibility for a different aspect of our application.
- In these scenarios it is not uncommon that one of the processes needs to synchronously get data from another one.
- The Spring Framework offers a range of tools comprehensively called *Spring Remoting* that allows us to invoke remote services as if they were, at least to some extent, available locally.

## What is Spring Remoting?

- The Spring approach to HTTP Remoting allows clients to communicate with the Spring-hosted server code via HTTP without the client code requiring any knowledge of HTTP being used.
- Instead, the client Java code only "sees" normal business-related Java objects (usually interfaces) rather than HTTP-specific objects.
- Spring HTTP Remoting generally requires Spring and Java on both the server side and client side.
- However, if those two requirements can be met, Spring HTTP Remoting is easily applied.

The following steps allow HTTP communication between Spring-hosted clients and servers:

- Create or use an existing Spring bean that typically implements a Java interface.
- Create the Spring XML configuration file for associating the bean created in step #1 with a Spring application context.

## What is Spring Remoting? Continued

- Create or add to the `web.xml` file. This third step is the first step that is more particular to Spring HTTP Remoting, but is still generally applicable with the Spring MVC framework. This step includes adding the servlet class and URL mappings. The most important part of this step is to specify the Spring **DispatcherServlet**.
- Create the Spring-specific servlet context file. This XML name is prescribed by the convention of servlet name followed by a hyphen and the word servlet. In other words, if the servlet was called "somewebthing" in the `web.xml` file, this Spring servlet configuration file would be called `somewebthing-servlet.xml`. This file contains the configuration for the **HttpInvokerServiceExporter** and URL mapping information.

## What is Spring Remoting? Continued

Spring framework supports the following remoting technologies:

- Remote Method Invocation (RMI)
- Spring's HTTP invoker
- Hessian
- Burlap
- JAX-RPC (J2EE 1.4 API)
- JAX-WS (Java EE 5 and Java EE 6 API)
- JMS

## What is JAX-WS?

- Java™ API for XML-Based Web Services (JAX-WS) is the next generation web services programming model complementing the foundation provided by the Java API for XML-based RPC (JAX-RPC) programming model.
- Using JAX-WS, development of web services and clients is simplified with more platform independence for Java applications by the use of dynamic proxies and Java annotations.
- JAX-WS is a programming model that simplifies application development through support of a standard, annotation-based model to develop web service applications and clients.

## What is JAX-WS? Continued — Annotations

- JAX-WS provides support for annotating Java classes with metadata to indicate that the Java class is a Web service.
- JAX-WS supports the use of annotations based on the Metadata Facility for the Java Programming Language (JSR 175) specification, the Web Services Metadata for the Java Platform (JSR 181) specification and annotations defined by the JAX-WS 2.2 specification.
- For example, you can embed a simple `@WebService` tag in the Java source to expose the bean as a web service:

```java
@WebService
public class QuoteBean implements StockQuote {
    public float getQuote(String sym) { ... }
}
```

- The `@WebService` annotation tells the server runtime environment to expose all public methods on that bean as a web service.

## REST (Representational State Transfer)

- REST is an architectural style for designing web-based applications.
- It defines a set of guidelines/constraints applied to elements within the architecture.

## REST Constraints

1. **Client Server**
   - A client sends a request to the server and the server responds with a response.
   - Advantages:
     - Separation of concern
   - Design Trade-off:
     - Centralized architecture
2. **Stateless**
   - Each request from client to server must contain all the information necessary to understand the request.
   - Advantages:
     - Simplifies implementation
   - Design Trade-off:
     - Reduced network performance

## REST Constraints

3. **Cache**
   - In order to improve network efficiency, cache constraints require that data within a response to a request be labelled as cacheable or non-cacheable.
   - Advantages:
     - Can partially or completely eliminate some interactions
   - Design Trade-off:
     - Decreased reliability
4. **Uniform Interface**
   - Every service needs to use the HTTP interface the same way.
     - For e.g. GET requests to get or read something, and this should be the same across the internet.
   - Advantages:
     - Maintains uniformity; implementation is decoupled from the API
   - Design Trade-off:
     - Might degrade efficiency

## Uniformity Guiding Principles

1. **Identification of resources**
   - Every resource on the internet should be identified by a unique identifier via a URI.
   - Advantages:
     - Decoupled from the implementation and the format of the response
2. **Resource Manipulation**
   - Client should have the ability to manipulate the representation of a resource.
   - Advantages:
     - Decoupling of representation of a resource from the URI (giving the ability of choosing formats to the client)

## Uniformity Guiding Principles

3. **Self-Descriptive messages**
   - To keep communication stateless, you need to send all the necessary information that can self-describe the request as well as the state of the resource. E.g. Method types, HTTP headers can help to keep the communication stateless.
   - Advantages:
     - Simplifies implementation and APIs
4. **HATEOAS**
   - Response of an API or state of resources should include links to other related resources.
   - Advantages:
     - Clients don't require to remember all the URIs

## REST Constraints

5. **Layered System**
   - Each layer has a set of defined responsibilities/functionalities. Each layer responds only to the layer above.
   - Advantages:
     - Separation of concern, loosely coupled, can be evolved separately
   - Design Trade-off:
     - Low performance, adds latency
6. **Code-On-Demand**
   - Only optional constraint
   - Server sends executable software code to the client

## REST Resource Naming Guide

- Use nouns to represent resources
  - Document — `/users/{id}`
  - Collection — `/users`
  - Store — `/users/{id}/playlists`
  - Controller (verb) — `/users/{id}/playlist/play`
- Use forward slash (`/`) to indicate hierarchical relationships
- Do not use a trailing forward slash (`/`) in URIs — `/endpoint`
- Use hyphens (`-`) to improve the readability of URIs
- Do not use underscores (`_`)
- Use lowercase letters in URIs
- Do not use file extensions
- Never use CRUD function names in URIs
- Use API versioning
- Use the query component to filter a URI collection

Reference: <https://restfulapi.net/resource-naming/>

## REST API Guidelines

1. **Errors**
   - Client errors
   - These are generally "4xx" HTTP error codes
     - E.g. 400 > Bad Request, 404 > Page not found
2. **Faults**
   - Server errors
   - These are generally "5xx" HTTP error codes
     - E.g. 500 > Internal Server Error, 503 > Service Unavailable
3. **Ignore Rule**
   - For loosely coupled clients where the exact shape of the data is not known before the call, if the server returns something the client wasn't expecting, the client MUST safely ignore it.

## REST API Guidelines

4. **Variable order rule**
   - Clients MUST NOT rely on the order in which data appears in JSON service responses.
   - Services MAY support the use of the `$orderBy` querystring parameter to specify the order of elements within a JSON array.
5. **URL Structure**
   - Humans SHOULD be able to easily read and construct URLs.
   - E.g. `https://api.contoso.com/v1.0/people/jdoe@contoso.com/inbox`
6. **Supported Methods**
   - Operations MUST use the proper HTTP methods whenever possible, and operation idempotency MUST be respected.
   - Below is a list of methods that REST services SHOULD support. Not all resources will support all methods, but all resources using the methods below MUST conform to their usage.

## Supported Methods

| Method | Description | Is Idempotent |
| --- | --- | --- |
| GET | Return the current value of an object | True |
| PUT | Replace an object, or create a named object, when applicable | True |
| DELETE | Delete an object | True |
| POST | Create a new object based on the data provided, or submit a command | False |
| HEAD | Return metadata of an object for a GET response. Resources that support the GET method MAY support the HEAD method as well | True |
| PATCH | Apply a partial update to an object | False |
| OPTIONS | Get information about a request; see below for details | True |

Example request/response with hypermedia links:

```http
POST /orders
Host: example.org
Content-Type: application/vnd.example+xml

<order xmlns="http://shemas.example.org/">
  <item qty="2">ITEM-1</item>
</order>
```

```http
HTTP/1.1 201 Order created
Location: http://example.org/orders/1234
Content-Type: application/vnd.example+xml

<order xmlns="http://shemas.example.org/">
  <item qty="2">ITEM-1</item>
  <next xmlns="http://schemas.example.org/state-machine"
    rel="payment"
    uri="http://example.org/orders/1234/payment" />
  <next xmlns="http://schemas.example.org/state-machine"
    rel="self"
    uri="http://example.org/orders/1234" />
</order>
```

```http
DELETE /orders/1234
Host: example.org
```

## REST API Guidelines

7. **POST**
   - POST operations SHOULD support the Location response header to specify the location of any created resource that was not explicitly named, via the Location header.
   - As an example, imagine a service that allows creation of hosted servers, which will be named by the service:
     - `POST http://api.contoso.com/account1/servers`
     - The response would be something like:

       ```http
       201 Created
       Location: http://api.contoso.com/account1/servers/server321
       ```
8. **URL Structure**
   - Humans SHOULD be able to easily read and construct URLs.
   - E.g. `https://api.contoso.com/v1.0/people/jdoe@contoso.com/inbox`

## REST API Guidelines

9. **Specifying headers as query parameters**
   - Some headers pose challenges for some scenarios such as AJAX clients, especially when making cross-domain calls where adding headers MAY not be supported. As such, some headers MAY be accepted as query parameters.
   - Required headers with security sensitivity or sensitive data (e.g., Authorization header, PII) MIGHT NOT be appropriate as parameters.
10. **Error condition responses**
    - For non-success conditions, developers SHOULD be able to write one piece of code that handles errors consistently across different services.

## REST API Guidelines

11. **Sorting Collections**
    - The results of a collection query MAY be sorted based on property values. The property is determined by the value of the `$orderBy` query parameter.
    - For e.g. `GET https://api.contoso.com/v1.0/people?$orderBy=name`
12. **Filtering**
    - The `$filter` querystring parameter allows clients to filter a collection of resources that are addressed by a request URL.
    - For e.g. `GET https://api.contoso.com/v1.0/products?$filter=price lt 10.00`
13. **Pagination**
    - Server-driven pagination
    - Client-driven pagination
      - Clients MAY use `$top` and `$skip` query parameters to specify a number of results to return and an offset.
      - E.g. `GET http://api.contoso.com/v1.0/people?$top=5&$skip=2 HTTP/1.1`

## Standard Request Headers

<img width="760" alt="Table of standard request headers: Authorization, Date, Accept, Accept-Encoding, Accept-Language, Accept-Charset, Content-Type, Prefer, If-Match/If-None-Match/If-Range" src="assets/images/slide-33-img1.png">

## Standard Response Headers

<img width="680" alt="Table of standard response headers: Date, Content-Type, Content-Encoding, Preference-Applied, ETag" src="assets/images/slide-34-img1.png">

## REST Maturity Model

- **Level 0:** XML-RPC or SOAP services
- **Level 1:** Multiple URIs, one HTTP method
- **Level 2:** Multiple HTTP methods, proper error code responses
- **Level 3:** HATEOAS (Hypertext As The Engine Of Application State)

<img width="600" alt="Richardson Maturity Model: from the Swamp of POX up to the Glory of REST" src="assets/images/slide-35-img1.png">

Reference: <https://martinfowler.com/articles/richardsonMaturityModel.html>

## REST Maturity Model Examples

| Level 0 | Level 1 | Level 2 |
| --- | --- | --- |
| (single endpoint, POX) | `/addUser` | `/user` |
| | `/deleteUser` | `/article` |
| | `/addArticle` | |
| | `/getArticle` | |
| **POST** | **POST** | **GET, PUT, POST, DELETE, etc.** |

Level 0 example payload:

```xml
<add-user>
    <userId>1234</userId>
    <name>John Doe</name>
</add-user>
```

## REST Maturity Model Examples

**Level 3**

Request:

```http
GET /user/1234
```

Part of a Netflix document (hypermedia links):

```xml
<link href="http://api.netflix.com/catalog/titles/series/70023522/cast"
      rel="http://schemas.netflix.com/catalog/people" title="cast">
  <cast>
    <link href="http://api.netflix.com/catalog/people/30011713"
          rel="http://schemas.netflix.com/catalog/person"
          title="Steve Carell"/>
    <link href="http://api.netflix.com/catalog/people/30014922"
          rel="http://schemas.netflix.com/catalog/person"
          title="John Krasinski"/>
    <link href="http://api.netflix.com/catalog/people/20047634"
          rel="http://schemas.netflix.com/catalog/person"
          title="Jenna Fischer"/>
    <link href="http://api.netflix.com/catalog/people/20028105"
          rel="http://schemas.netflix.com/catalog/person"
          title="Rainn Wilson"/>
    ...
  </cast>
</link>
```

Response:

```json
{
  "name": "John Doe",
  "id": 1234,
  "articles": "http://api.news.com/user/1234/articles",
  "firstArticle": "http://api.news.com/user/1234/article/1",
  "latestArticle": "http://api.news.com/user/1234/article/17",
  "popularArticle": "http://api.news.com/user/1234/article/8"
}
```

Reference: <https://www.crummy.com/writing/speaking/2008-QCon/act3.html>

## OAuth Definition

- OAuth is an open-standard authorization protocol or framework that describes how unrelated servers and services can safely allow authenticated access to their assets without sharing the initial, related, single logon credential.
- Service to authorize another service, not a person.
- In order to solve the problem of two unrelated services trying to access each other on behalf of a user, a standard was created — OAuth.
- All three have to work together, involving multiple approvals for the completed transaction to get authorized.
- The current version, OAuth 2.0, is widely used.

## OAuth Examples

- The simplest example of OAuth is when you go to log onto a website and it offers one or more opportunities to log on using another website's/service's logon.
- An end-user using a third-party printing service to print picture files stored on an unrelated web server.
- A user sending cloud-stored files to another user via email, when the cloud storage and email systems are otherwise unrelated other than supporting the OAuth framework (e.g., Google Gmail and Microsoft OneDrive).

## OAuth Example — "Log in with Facebook"

<img width="460" alt="OAuth consent dialog: &quot;Log in with Facebook&quot; — ABC Service will receive your public profile, friend list and Timeline posts" src="assets/images/slide-40-img1.png">

## OAuth Flow — Photo Print Example (Steps 1–4)

<img width="330" alt="OAuth flow steps 1-4: user requests photo printing service, which redirects to the authorization server" src="assets/images/slide-41-img1.png">

<img width="330" alt="OAuth flow step 2" src="assets/images/slide-41-img2.png">

<img width="330" alt="OAuth flow step 3" src="assets/images/slide-41-img3.png">

<img width="330" alt="OAuth flow step 4" src="assets/images/slide-41-img4.png">

## OAuth Flow — Photo Print Example (Steps 5–8)

<img width="330" alt="OAuth flow steps 5-8: auth token and access token exchange, API call to Google Drive" src="assets/images/slide-42-img1.png">

<img width="330" alt="OAuth flow step 6" src="assets/images/slide-42-img2.png">

<img width="330" alt="OAuth flow step 7" src="assets/images/slide-42-img3.png">

<img width="330" alt="OAuth flow step 8" src="assets/images/slide-42-img4.png">

## OAuth Flow — Photo Print Example (Step 9)

<img width="420" alt="OAuth flow step 9: photo printing service reads the photo from Google Drive" src="assets/images/slide-43-img1.png">

## Terminologies

- **Resource:** The thing being accessed (e.g. photos on Google Drive)
- **Resource Owner:** Person who can grant access to the protected resource
- **Resource Server:** The server hosting the protected resource
- **Client:** Application which makes a request to a protected service on behalf of the resource owner and with its authorization
- **Authentication Server:** Server responsible for making sure whoever is accessing the resource server is authorized

## OAuth vs. OpenID

- OpenID *is* about authentication (i.e. I can identify myself with a URL).
- It is a simple identity layer on top of OAuth 2.0.
- It allows clients to verify the identity of the end-user based on the authentication performed by an authorization server, as well as to obtain basic profile information about the end-user.
- OpenID is for humans logging into machines; OAuth is for machines logging into machines on behalf of humans.

## RPC: CORBA, IIOP, gRPC

*(Section placeholder — remote procedure call technologies: CORBA, IIOP, gRPC.)*

## GraphQL

- GraphQL is a query language to fetch data from any kind of API. It's not a server, client or database.
- **History:** Initially built by developers at Facebook and later taken over by the open source community in 2015.
- **Why GraphQL:**
  - Independent of the structure of data stored — i.e. one can use SQL databases like Aurora, MSSQL or NoSQL databases like Mongo
  - One needs to fetch data from multiple sources in a better way
  - Wants to minimize calls to the server

## GraphQL

- Wants to show only related data found by a query
- Fewer changes to application APIs
- Client gets what it wants

Request:

```graphql
{
  bookById(id: "book-1") {
    id
    name
    pageCount
    author {
      firstName
      lastName
    }
  }
}
```

Response:

```json
{
  "bookById": {
    "id": "book-1",
    "name": "Harry Potter and the Philosopher's Stone",
    "pageCount": 223,
    "author": {
      "firstName": "Joanne",
      "lastName": "Rowling"
    }
  }
}
```

## GraphQL — In Action (Java)

Refer to: <https://www.graphql-java.com/tutorials/getting-started-with-spring-boot/>

- Schemas are statically typed
- The server knows the shape of every object you can query
- **Schema file** — define the GQL schema
- **Data fetchers** — actual data fetch implementation
- A data fetcher can be any ORM, collection of objects, etc.
- **GraphQL Provider** — instantiates the defined schema and binds the data fetchers

<img width="600" alt="GraphQL for Java build flow: Schema file parsed into TypeDefinitionRegistry, Data fetchers registered as Runtime Wiring, combined into an executable GraphQLSchema, then built into GraphQL" src="assets/images/slide-49-img1.png">

## GraphQL — REST vs GraphQL

| REST | GraphQL |
| --- | --- |
| Over/under fetching data | Fetches required data only |
| Data loading from multiple URLs/sources | Can get all required data from a single source |
| Server determines share and size of data resources | Server declares all available data and the client can ask for specific data |
| Auto caching and better error handling | No auto caching, and better error handling needed |

## API First Approach

- The API First approach involves having your APIs as the first and primary element of your product and service strategy.
- API First means you're building an API from the ground up to be consumed in an optimal fashion by client applications and services.

## Model Companies

<img width="520" alt="Model companies: Netflix, Facebook, Amazon" src="assets/images/slide-52-img1.png">

## Life In a Monolith

<img width="620" alt="Life in a monolith: frontend and backend developers, multiple clients calling a single API over one Implementation and Database" src="assets/images/slide-53-img1.png">

## Code First Approach

<img width="680" alt="Code first: code in the IDE, check-in to the source repository, deploy; the API development environment consumes it to write tests, debug and document" src="assets/images/slide-54-img1.png">

## Three Principles of API First Design

1. Your API is the first user interface of your application.
2. Your API comes first, then the implementation.
3. Your API is described (and maybe even self-descriptive).

## An API First Approach

<img width="680" alt="An API first approach: frontend developers work against API mocks per client while backend developers build the implementation and database independently" src="assets/images/slide-56-img1.png">

## When the API Comes First

<img width="720" alt="When the API comes first: the API development environment designs, mocks and writes tests first, then code-gen to the IDE, check-in to the source repository, and deploy" src="assets/images/slide-57-img1.png">

## The Jeff Bezos Mandate

*(This was issued in 2002.)*

- All teams will henceforth expose their data and functionality through service interfaces.
- Teams must communicate with each other through these interfaces.
- There will be no other form of inter-process communication allowed: no direct linking, no direct reads of another team's data store, no shared-memory model, no back-doors whatsoever. The only communication allowed is via service interface calls over the network.
- It doesn't matter what technology you use.
- All service interfaces, without exception, must be designed from the ground up to be externalizable. That is to say, the team must plan and design to be able to expose the interface to developers in the outside world. No exceptions.
- The mandate closed with: Anyone who doesn't do this will be fired. Thank you; have a nice day!

## API Artifact as Secondary Citizen

- 30% of the world's companies are trying to build a digital ecosystem
- Platforms account for a majority of the internet's revenue
- APIs are the centerfold to the Platform and API Economy
- APIs driving strategic business goals with unique business models

## API First Benefits

- Reduced interdependencies, allows teams to work at their own pace
- Faster development and delivery
- Easier expansion to different interfaces, clients and views
- Developer-friendly services to build ecosystems and platforms

## API First Adoption Guidelines

1. Planning for the Shift
2. Conceptualizing the Service
3. Developing the Service
4. Deploying and Consuming the Service

## Planning the Shift

<img width="680" alt="Example API-first process: Proposal → Align → Review → Design → Verify → Develop → Deploy. Used by PayPal." src="assets/images/slide-62-img1.png">

## Conceptualizing the Service: The Top-Down Approach

<img width="580" alt="Top-down approach: business need and consumer need drive an API layer that serves Web, Mobile, IoT devices and service components, backed by database, backend language and application servers" src="assets/images/slide-63-img1.png">

## Developing the Service

<img width="580" alt="Developing the service tooling: SwaggerHub for design and documentation, ServiceV Pro for mocking and virtualization, SoapUI for development and testing" src="assets/images/slide-64-img1.png">

## The Platform for API First

SwaggerHub is the API design and documentation platform built for teams to drive consistency and discipline across their API development workflow.

- Faster, standardized design
- Centralized, secure collaboration
- Hosted, interactive documentation

<img width="640" alt="SwaggerHub platform benefits: faster standardized design, centralized secure collaboration, hosted interactive documentation" src="assets/images/slide-65-img1.png">

## Resource: Employee — GET and POST

<img width="760" alt="Resource: Employee. GET gives info for an array of employees (query parameters bodyLimit, pageLimit; responses 200 payload with ID, Name, Title). POST allows posting info of a new employee (payload ID, Name, Title; responses 200)." src="assets/images/slide-66-img1.png">

## Other Optional Topics

- **Other:** RSS, AtomPub (@Makrand Ranade). Optional in case you want to pick them up.
- **Guidelines:** HTTP/2–3 provisions for good API calls.
- **Protocol:** Binary data transfer over the internet.
- **Security:** SAAJ, SAML.
- **Ethical web:** <https://www.w3.org/TR/design-principles/#one-time-events>

## Webservice Vulnerabilities

## Injection Flaws

**Injection Flaws** — a classic failure to filter untrusted input.

If your web application takes user input and inserts that user input into a back-end database, shell command, or operating system call, your application may be susceptible to an injection flaw.

- LDAP injection
- XML injection
- XPath injection
- OS command injection
- HTML injection

## SQL Injection Example

Malicious login payload:

```xml
<login>
  <username> ' or ''='</username>
  <password>' or ''='</password>
</login>
```

Which results in the following SQL:

```sql
SELECT * FROM users WHERE username ='' or ''='' and Password = '' or ''=''
```

Returning all records in the database and possibly logging us in.

**Step 5: Type Conversions** — we can also try exposing the database by sending in type conversions that surely will fail:

```xml
<login>
  <username>CAST('eviware' AS SIGNED INTEGER)</username>
  <password>yesitdoes!</password>
</login>
```

## Prevention

- Verify that the data is what you expect.
- For instance, if you expect your function to be passed a string that contains a user's first name, should it contain any special characters?
- **John** is a valid name. But, **J&lt;o&gt;hn** isn't. Both user names need to be run through a validation function in order for the web application to determine whether the data is what the developer expects.

## Broken Authentication

Incorrect implementation of Authentication and Session Management functions, which allows attackers to exploit and impersonate legitimate users online.

Examples:

- Credential stuffing
- Application session timeouts aren't set properly
- Passwords are not properly hashed and salted

Prevention:

- Multi-factor authentication
- Implement weak-password checks
- Session IDs should not be in the URL, should be securely stored and invalidated after logout, and use absolute timeouts.

## Capture and Replay Attacks

<img width="640" alt="Man-in-the-middle capture and replay: attacker sniffs the original connection between victim and server and replays MITM traffic" src="assets/images/slide-73-img1.png">

- Because web messages are transmitted over the Internet, they are prone to man-in-the-middle attacks.
- For example, a hacker may capture and replay a SOAP request to make a monetary transfer, or
- modify the request before it reaches its destination.
- **Prevention:**
  - Sender and receiver should establish a completely random session key which is valid for only one transaction
  - Using timestamps on all messages
  - A password for each transaction that's only used once and discarded

## WSDL and Access Scanning

- A WSDL document contains information such as available operations, message content, and available endpoints.
- This could make it easier for an unauthorized user to mount an attack.
- **For example,** attackers can determine valid request formats by examining the schemas and message descriptions in the WSDL that can contain operations such as `getItemByTitle`, `getItemById`, `placeOrder`, `getPendingOrders`, etc.
- With this information, the attacker may be able to guess other possibly hidden operations such as `updateItem`, and perhaps use this information to place items on sale and then place orders using newly discounted prices.
- **Prevention:**
  - Avoid publishing WSDL on UDDI, or lock down access to UDDI using access control features
  - Disable documentation of the WSDL container

## XML External Entity (XXE) Attack

- XXE injection attacks exploit support for XML external entities and are used against web applications that process XML inputs.
- This attack may lead to the disclosure of confidential data, denial of service, server-side request forgery, port scanning from the perspective of the machine where the parser is located, and other system impacts.

```xml
<?xml version="1.0" encoding="ISO-8859-1"?> <!DOCTYPE foo [
<!ELEMENT foo ANY >
<!ENTITY xxe SYSTEM "file:///etc/passwd" >]> <foo>&xxe;</foo>
```

## DoS Attacks

- A **Denial-of-Service (DoS) attack** is an attack meant to shut down a machine or network, making it inaccessible to its intended users.
- DoS attacks accomplish this by flooding the target with traffic, or sending it information that triggers a crash.

<img width="580" alt="DoS attack: an attacker directs a botnet to flood a targeted victim with HTTP GET /index.php requests" src="assets/images/slide-76-img1.png">

## Rules for Securing Web-Services

- **Transport Confidentiality:** All communication with and between web services containing sensitive features, an authenticated session, or transfer of sensitive data must be encrypted using well-configured TLS.
- **Server/User Authentication:** The service consumer should verify the server certificate is issued by a trusted provider, is not expired, is not revoked, matches the domain name of the service, and that the server has proven that it has the private key associated with the public key certificate.
- **Transport Encoding:** SOAP encoding styles are meant to move data between software objects into XML format and back again.
- **Authorization:** A web service should authorize its clients whether they have access to the method or requested resource.
- **Schema Validation:** Web services must validate SOAP payloads against their associated XML schema definition (XSD).
- **Content Validation:** Web services need to validate input before consuming it. Content validation for XML input should include:
  - Validation against malformed XML entities
  - Validation against XML Bomb attacks
  - Validating inputs using a strong white list
  - Validating against external entity attacks

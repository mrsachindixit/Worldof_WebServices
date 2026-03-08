## Slide 1

World of Web Service


By Sachin Dixit




## Basics 


- Services   
- Web Services   
- Interface   
- API   
- Conways Law  
- SOA   
- Services bus ESB  
- Events hub  
- EIP (list them)   
  
What is the definition of above ? and what is the difference ?


![](assets/images/slide-2-img.png)


## Basics again


![](assets/images/slide-3-img.png)


## 2-Tier Architecture




- Client Tier  
	- The user interface and application programs are run on client side  
- Data Tier  
	- Database server  
  
- Advantages   
	- Fast and easy to implement  
	- Communication Faster  
	- Suitable where business rules/logic/operations are static   
- Disadvantages  
	- Performance degrade with scale   
	- Data integrity due to race conditions  



![](assets/images/slide-4-img.jpg)


## 3-Tier Architecture


- Presentation tier  
	- Represents the clients.  
	- HTML,CSS,JavaScript (React/Angular/Vue)  
- Business/Application tier   
	- Acts as an intermediary for partially processed data , hold application logic.  
	- Spring , .Net , Javascript with NodeJs    
- Data tier   
	- Database server.  
	- MySQL , MongoDB, SQLite,PostgreSQL  



![](assets/images/slide-5-img.jpg)


## 3-Tier Architecture Continued..





- Advantages  
	- Scalability – Each tier can scale horizontally  
	- High degree of flexibility in deployment   
	- Better performance – caching at presentation tier  
	- Improved data integrity  
	- Improved security  
	- Make use of distributed computing  
  
- Disadvantages  
	- Increased complexity of implementation  
	- Increased Teams and Efforts   
	- Complicate Observability


## 3-Tier Architectures : Monolith Vs Microservices




![](assets/images/slide-7-img.jpg)


## N tier Era


- Logical Layers  
- Physical Tiers  
- Clustered Scalability   
- VM compatible   
- Mostly Fast but entangled  
- PM syndrome !   
  
Credit : https://docs.microsoft.com/en-us/azure/architecture/guide/architecture-styles/n-tier


![](assets/images/slide-8-img.png)


![](assets/images/slide-8-img.png)


## What is SOAP?  
- SOAP (Simple Object Access Protocol) is a lightweight protocol intended for exchanging structured information in a decentralized, distributed environment.  
- SOAP uses XML technologies to define an extensible messaging framework, which provides a message construct that can be exchanged over a variety of underlying protocols.  
- The framework has been designed to be independent of any particular programming model and other implementation-specific semantics.  
- SOAP is a way for a program running in one operating system to communicate with a program running in either the same or a different operating system, using HTTP (or any other transport protocol) and XML.  



## What is SOAP? Continued..  
- SOAP is interoperable:
- 	i.e. SOAP can be used over any transport protocol such as TCP, HTTP, SMTP.  
- SOAP is independent:
  	- SOAP allows for any programming model and is not tied to RPC.
  	- SOAP defines a model for processing individual, one-way messages.
  	- SOAP also allows for any number of message exchange patterns (MEPs).  
  
One-Way Message:  



![](assets/images/slide-10-img.png)


## What is SOAP? Continued..  
  
- Request/Response  
  
- SOAP Message FormatSOAP message consists of three parts:
- 1.SOAP Envelope: defines an overall framework for expressing what is in a message and who should deal with it.
- 2.SOAP Header (optional): The Header element is a generic container for control information.
- 3.SOAP Body: The Body element represents the message payload.  



![](assets/images/slide-11-img.png)


## What is SOAP? Continued..  
- SOAP in Code:  
- SOAP Message Embedded in HTTP Request:  
```
<SOAP-ENV:Envelope  
  xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"  
  SOAPENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">  
  <SOAP-ENV:Body>  
       <m:GetLastTradePrice xmlns:m="Some-URI">  
           <symbol>DIS</symbol>  
       </m:GetLastTradePrice>  
   </SOAP-ENV:Body>  
</SOAP-ENV:Envelope>

```
## What is SOAP? Continued..  
SOAP Message Embedded in HTTP Response:  
```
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
- In these scenarios is not uncommon that one of the processes needs to synchronously get data from another one.  
- The Spring Framework offers a range of tools comprehensively called Spring Remoting that allows us to invoke remote services as if they were, at least to some extent, available locally.  



## What is Spring Remoting?  
- The Spring approach to HTTP Remoting allows clients to communicate with the Spring-hosted server code via HTTP without the client code requiring any knowledge of HTTP being used.  
- Instead, the client Java code only "sees" normal business-related Java objects (usually interfaces) rather than HTTP-specific objects.  
- Spring HTTP Remoting generally requires Spring and Java on both the server side and client side.  
- However, if those two requirements can be met, Spring HTTP Remoting is easily applied.  
  
The following steps allow HTTP communication between Spring-hosted clients and servers.  
- Create or use an existing Spring bean that typically implements a Java interface.  
- Create the Spring XML configuration file for associating the bean created in step #1 with a Spring application context.  



## What is Spring Remoting? Continued..  
  
- Create or add to web.xml file.This third step is the first step that is more particular to Spring HTTP Remoting, but is still generally applicable with Spring MVC framework. This step includes adding the servlet class and URL mappings. The most important part of this step is to specify the Spring DispatcherServlet.  
- Create the Spring-specific servlet context file.This XML name is prescribed by the convention of servlet name followed by a hypen and the word servlet. In other words, if the servlet was called "somewebthing" in the web.xml file, this Spring servlet configuration file would be called somewebthing-servlet.xml. This file contains the configuration for the HttpInvokerServiceExporter and URL mapping information.


## What is Spring Remoting? Continued..  
Spring framework supports following remoting technologies:  
- Remote Method Invocation (RMI)  
- Spring's HTTP invoker  
- Hessian  
- Burlap  
- JAX-RPC (J2EE 1.4 API)  
- JAX-WS (Java EE 5 and Java EE 6 API)  
- JMS  
  



## What is JAX-WS?  
  
- Java™ API for XML-Based Web Services (JAX-WS) is the next generation web services programming model complimenting the foundation provided by the Java API for XML-based RPC (JAX-RPC) programming model.  
- Using JAX-WS, development of web services and clients is simplified with more platform independence for Java applications by the use of dynamic proxies and Java annotations.  
- JAX-WS is a programming model that simplifies application development through support of a standard, annotation-based model to develop web service applications and clients.  



## What is JAX-WS? Continued..Annotations  
- JAX-WS provides support for annotating Java classes with metadata to indicate that the Java class is a Web service.  
- JAX-WS supports the use of annotations based on the Metadata Facility for the Java Programming Language (JSR 175) specification, the Web Services Metadata for the Java Platform (JSR 181) specification and annotations defined by the JAX-WS 2.2 specification.  
- For example, you can embed a simple @WebService tag in the Java source to expose the bean as a web service.
```
@WebService
public class QuoteBean implements StockQuote
{​   	  public float getQuote(String sym) {​ ... }
}​
```
- The @WebService annotation tells the server runtime environment to expose all public methods on that bean as a web service.


## REST (Representational State Transfer) 


- REST is an architectural style for designing web based applications  
- It defines a set of guidelines/constraints applied to elements within the architecture 


## REST Constraints


- Client Server  
- A client sends request to the server and server responds with a response  
- Advantages:  
	- Separation of concern  
- Design Trade-off:  
	- Centralized Architecture  
- Stateless  
	- Each request from client to server must contain all the information necessary to understand the request  
- Advantages:  
	- Simplifies Implementation  
	- Design Trade-off:  
	- Reduced network performance  
   
  



## REST Constraints


- Cache  
	- In order to improve network efficiency, cache constraints require that data within a response to a request be labelled as cacheable or non-cacheable  
- Advantages:  
	- Can partially or completely eliminate some interactions  
- Design Trade-off:  
	- Decreased reliability  
- Uniform Interface  
	- Every service needs to use the http interface the same way  
	  	- For e.g. GET requests to get or read something and this should be same across the internet   
- Advantages:  
	- Maintains Uniformity, Implementation is decoupled from the API  
- Design Trade-off:  
	- Might degrade efficiency  
   
  



## Uniformity Guiding Principles


- Identification of resources  
	- Every resource on internet should be identified by unique identifier by an URI  
	- Advantages:  
	- Decoupled from the implementation and the format of the response  
- Resource Manipulation  
	- Client should have ability to manipulate representation of resource  
	- Advantages:  
- Decoupling of representation of resource from the URI (Giving ability of choosing formats to client)  
  
  



## Uniformity Guiding Principles


- Self-Descriptive messages  
	- To keep communication stateless, need to send all the necessary information that can self describe request as well as state of the resource. E.g. Method types, HTTP headers can help to keep the communication stateless   
- Advantages:  
	- Simplifies implementation and APIs  
- HATEOAS  
	- Response of API or state of resources should include links to other related resources  
- Advantages:  
	- Clients don’t require to remember all the URIs  
  
  



## REST Constraints


- Layered System  
	- Each layer has a set of defined responsibilities/functionalities. Each layer responds to only the layer above  
	- Advantages:  
		- Separation of concern, Loosely coupled, can be evolved separately  
	- Design Trade-off:  
		- Low Performance, adds latency  
- Code-On demand  
	- Only optional constraint  
	- Server sends executable software code to the client  
  
   
  



## REST Resource Naming Guide  
  



Use nouns to represent resources	  
Document  /users/{id}  
Collection /users  
Store users/{id}/playlists  
Controller  (verb) users/{id}/playlist/play  
Use forward slash (/) to indicate hierarchical relationships  
Do not use trailing forward slash (/) in URIs /endpoint   
Use hyphens (-) to improve the readability of URIs  
Do not use underscores ( _ )  
Use lowercase letters in URIs  
Do not use file extentions  
Never use CRUD function names in URIs  
Use API versioning  
Use query component to filter URI collection  
https://restfulapi.net/resource-naming/


## Slide 27

REST API Guidelines


Errors  
Client errors   
These are generally “4xx” HTTP error codes  
E.g. 400 > Bad Request, 404 > Page not found  
Faults  
Server errors  
These are generally “5xx” HTTP error codes  
E.g. 500 > Internal server error, 503 > Service Unavailable  
Ignore Rule  
For loosely coupled clients where the exact shape of the data is not known before the call, if the server returns something the client wasn't expecting, the client MUST safely ignore it.  
  
   
  



## Slide 28

REST API Guidelines


Variable order rule  
Clients MUST NOT rely on the order in which data appears in JSON service responses   
Services MAY support the use of the $orderBy querystring parameter to specify the order of elements within a JSON array  
URL Structure  
Humans SHOULD be able to easily read and construct URLs.  
E.g. https://api.contoso.com/v1.0/people/jdoe@contoso.com/inbox  
Supported Methods  
Operations MUST use the proper HTTP methods whenever possible, and operation idempotency MUST be respected.  
Below is a list of methods that REST services SHOULD support. Not all resources will support all methods, but all resources using the methods below MUST conform to their usage.  
  
   
  



## Slide 29

![](assets/images/slide-29-img.png)


![](assets/images/slide-29-img.png)


![](assets/images/slide-29-img.png)


![](assets/images/slide-29-img.png)


## Slide 30

REST API Guidelines


POST  
POST operations SHOULD support the Location response header to specify the location of any created resource that was not explicitly named, via the Location header.  
As an example, imagine a service that allows creation of hosted servers, which will be named by the service:  
POST http://api.contoso.com/account1/servers  
The response would be something like:  
201 Created  
Location: http://api.contoso.com/account1/servers/server321  
  
URL Structure  
Humans SHOULD be able to easily read and construct URLs.  
E.g. https://api.contoso.com/v1.0/people/jdoe@contoso.com/inbox  
  
   
  



## Slide 31

REST API Guidelines


Specifying headers as query parameters  
Some headers pose challenges for some scenarios such as AJAX clients, especially when making cross-domain calls where adding headers MAY not be supported. As such, some headers MAY be accepted as Query Parameters  
Required headers with security sensitivity or sensitive data (e.g., Authorization header, PII) MIGHT NOT be appropriate as parameters;  
Error condition responses  
For non success conditions, developers SHOULD be able to write one piece of code that handles errors consistently across different services.  
  
  
   
  



## Slide 32

REST API Guidelines


Sorting Collections  
The results of a collection query MAY be sorted based on property values. The property is determined by the value of the $orderBy query parameter.  
For e.g. GET https://api.contoso.com/v1.0/people?$orderBy=name  
Filtering  
The $filter querystring parameter allows clients to filter a collection of resources that are addressed by a request URL.  
For e.g. GET https://api.contoso.com/v1.0/products?$filter=price lt 10.00  
Pagination  
Server-driven pagination  
Client-driven pagination  
Clients MAY use $top and $skip query parameters to specify a number of results to return and an offset  
E.g. GET http://api.contoso.com/v1.0/people?$top=5&$skip=2 HTTP/1.1  
  
   
  



## Slide 33

Standard request headers  



![](assets/images/slide-33-img.png)


## Slide 34

Standard response headers  



![](assets/images/slide-34-img.png)


## Slide 35

Rest Maturity Model


![](assets/images/slide-35-img.png)


LEVEL 0:   
XML-RPC or SOAP services  
  
LEVEL 1:  
	Multiple URIs, one HTTP method  
  
LEVEL 2:  
Multiple HTTP methods, proper error code responses  
  
LEVEL 3:  
HATEOAS (Hypertext As The Engine Of Application State)  



https://martinfowler.com/articles/richardsonMaturityModel.html


## Slide 36

Rest Maturity Model Examples


 Level 0						Level 1						Level2	  
			      		/addUser			    		  /user		  
  					   	      /deleteUser					/article  
						    	      /addArticle				  
						             /getArticle  
								  POST					     GET, PUT,   
POST, DELETE, etc.


![](assets/images/slide-36-img.png)


## Slide 37

Rest Maturity Model Examples


 Level3  
			.


![](assets/images/slide-37-img.png)


https://www.crummy.com/writing/speaking/2008-QCon/act3.html


GET /user/1234			.  
Response:  
  



![](assets/images/slide-37-img.png)


## Slide 38

OAuth Definition


•OAuth is an open-standard authorization protocol or framework that describes how unrelated servers and services can safely allow authenticated access to their assets without sharing the initial, related, single logon credential.  
•Service to authorize another service, not a person  
•In order to solve the problem of two unrelated services trying to access each other on behalf of user there was a standard created OAuth  
•All three have to work together involving multiple approvals for the completed transaction to get authorized.  
•The current version OAuth2.0 is widely used  
  



## Slide 39

OAuth examples


• The simplest example of OAuth is when you go to log onto a website and it offers one or more opportunities to log on using another website’s/service’s logon.  
•An end-user using a third-party printing service to print picture files stored on an unrelated web server.  
•A user sending cloud-stored files to another user via email, when the cloud storage and email systems are otherwise unrelated other than supporting the OAuth framework (e.g., Google Gmail and Microsoft OneDrive).   



## Slide 40







![](assets/images/slide-40-img.png)


## Slide 41

OAuth Flow -  Photo print Example





![](assets/images/slide-41-img.png)


![](assets/images/slide-41-img.png)


![](assets/images/slide-41-img.png)


![](assets/images/slide-41-img.png)


## Slide 42

OAuth Flow -  Photo print Example





![](assets/images/slide-42-img.png)


![](assets/images/slide-42-img.png)


![](assets/images/slide-42-img.png)


![](assets/images/slide-42-img.png)


## Slide 43

OAuth Flow -  Photo print Example





![](assets/images/slide-43-img.png)


## Slide 44

Terminologies


•Resource : The thing being accessed (Ex. Photos on google drive)  
•Resource Owner : Person who can grant an access to the protected resource  
•Resource Server: The server hosting the protected resource  
•Client : Application which makes a request to protected service on behalf of the resource owner and it’s authorization  
•Authentication Server : Server responsible for making sure whoever is accessing the resource server is authorized  



## Slide 45

OAuth vs. OpenID  



  
OpenID is about authentication(i.e. I can identify myself with an url)  
It is a simple identity layer on the top of OAuth2.0  
It allows Clients to verify the identity of the End-User based on the authentication performed by an Authorization Server, as well as to obtain basic profile information about the End-User  
OpenID is for humans logging into machines, OAuth is for machines logging into machines on behalf of humans.


## Slide 46

RPC: corba,iiop,grpc:   





## Slide 47

GraphQL :


GraphQL is query language to fetch data from any kind of API. It’s not server, client or database.   
History: Initially Build by Developers at Facebook and later taken over by Open source community in 2015.  
Why GraphQL:  
-Independent of structure of data stored i.e. one can use SQL databases like Aurora, MSSQL or NoSQL databases like Mongo  
- One needs to fetch data from multiple sources with better way  
- Wants to minimize calls to server  
  
  
  



## Slide 48

- Wants to show only related data found by Query  
- Less changes to application API's   
- Client gets what it wants  
- Request                                     - Response   
  
  
  
  
  
  
  
  
  
  



GraphQL 


![](assets/images/slide-48-img.png)


![](assets/images/slide-48-img.png)


## Slide 49

GraphQL - In Action (Java)


Refer to - https://www.graphql-java.com/tutorials/getting-started-with-spring-boot/  
Schemas are Statically typed  
The server knows shape of every object you can query  
Schema file - Define GQL schema  
Data fetchers - Actual data fetch implementation  
Data fetcher can be any ORM, collection of object etc  
GraphQL Provider - Instantiates defined schema and   
binds the data fecthers  
  



![](assets/images/slide-49-img.png)


## Slide 50

GraphQL - Rest VS GraphQL:


  



## Slide 51

API first approach  
  



The API First approach involves having your APIs as the first and primary element of your  product and service strategy.  
  
 API First means you’re building an API from the ground up to be consumed in an optimal fashion by client applications and services


## Slide 52

Model Companies


![](assets/images/slide-52-img.png)


## Slide 53

Life In a Monolith  



![](assets/images/slide-53-img.png)


## Slide 54

Code First Approach


![](assets/images/slide-54-img.png)


## Slide 55

Three principles of API First Design


1. Your API is the first user interface of your application  
2. Your API comes first, then the implementation  
3. Your API is described (and maybe even self-descriptive)


## Slide 56

An API First Approach


![](assets/images/slide-56-img.png)


![](assets/images/slide-56-img.png)


![](assets/images/slide-56-img.png)


## Slide 57

When the API comes first  



![](assets/images/slide-57-img.png)


## Slide 58

The Jeff Bezos Mandate  



![](assets/images/slide-58-img.png)


![](assets/images/slide-58-img.png)


## Slide 59

API Artifact as Secondary Citizen


30% of world’s companies are trying to build a digital ecosystem  
Platforms account for a majority of the internet’s revenue  
APIs are the centerfold to Platform and API Economy  
APIs driving strategic business goals with unique business models


## Slide 60

API First Benefits


![](assets/images/slide-60-img.png)


## Slide 61

API First Adoption Guidelines


![](assets/images/slide-61-img.png)


## Slide 62

Planning the Shift


![](assets/images/slide-62-img.png)


## Slide 63

Conceptualizing the Service: The Top Down Approach


![](assets/images/slide-63-img.png)


## Slide 64

![](assets/images/slide-64-img.png)


## Slide 65

![](assets/images/slide-65-img.png)


## Slide 66

  



![](assets/images/slide-66-img.png)


![](assets/images/slide-66-img.png)


![](assets/images/slide-66-img.png)


## Slide 67

Other optional topics 


Other : RSS, AtomPub @Makrand Ranade  
 Optional in case you want to pick up.  
Guidelines : http2-3 provisions for good API calls .  
Protocol : Binary data transfer over internet  
Security : SaaJ , SAML   
Ethical web https://www.w3.org/TR/design-principles/#one-time-events   



## Slide 68

Webservice Vulnerabilities


![](assets/images/slide-68-img.png)


## Slide 69

Injection Flaws


## Slide 70

SQL Injection Example


![](assets/images/slide-70-img.png)


## Slide 71

Prevention 


Verify that the data is what you expect.  
For instance, if you expect your function to be passed a string that contains a user’s first name, should it contain any special characters?  
John is a valid name. But, J<o>hn isn’t. Both user names need to be ran through a validation function and in order for the web application to determine whether the data is what the developer expects.


## Slide 72

Broken Authentication


Incorrect Implementation of Authentication and Session Management functions, which allows attackers exploit to impersonate legitimate users online.  
Examples:-  
Credential stuffing  
Application session timeouts aren't set properly  
Passwords are not properly hashed and salted  
  
Prevention:   
Multi-factor authentication  
Implement weak-password checks,   
Session IDs should not be in the URL, be securely stored and invalidated after logout, and absolute timeouts.  
  
  



![](assets/images/slide-72-img.png)


## Slide 73

Capture and Replay Attacks


Web messages are transmitted over the Internet, they are prone to man-in-the-middle attacks.  
For example, a hacker may capture and replay a SOAP request to make a monetary transfer, or  
modify the request before it reaches its destination  
Prevention:   
sender and receiver should establish a completely random session key which is valid for only one transaction  
Using timestamps on all messages.  
password for each transaction that's only used once and discarded.  
  



![](assets/images/slide-73-img.png)


## Slide 74

WSDL and Access Scanning


A WSDL document contains information such as available operations, messages content, endpoints available.  
This could make it easier for an unauthorized user to mount an attack.  
For example, attackers can determine valid request formats by examining the schemas and message descriptions in the WSDL that can contain operations such as getItemByTitle, getItemById, placeOrder, getPendingOrders, etc.  
this information, the attacker may be able to guess other possibly hidden operations such as updateItem, and perhaps use this information to place items on sale and then place orders using newly discounted prices.  
Prevention:  
Avoid publishing WSDL on UDDI or locking down access to UDDI using access control feature  
Disable documentation of WSDL container 


![](assets/images/slide-74-img.png)


## Slide 75

XML External Entity (XXE) Attack


XXE injection attacks exploit support for XML external entities and are used against web applications that process XML inputs.   
This attack may lead to the disclosure of confidential data, denial of service, server side request forgery, port scanning from the perspective of the machine where the parser is located, and other system impacts.  
  
  



![](assets/images/slide-75-img.png)


## Slide 76

DoS Attacks


A Denial-of-Service (DoS) attack is an attack meant to shut down a machine or network, making it inaccessible to its intended users  
DoS attacks accomplish this by flooding the target with traffic, or sending it information that triggers a crash.


![](assets/images/slide-76-img.png)


## Slide 77

Rules for Securing Web-Services


Transport Confidentiality :- All communication with and between web services containing sensitive features, an authenticated session, or transfer of sensitive data must be encrypted using well-configured TLS.  
Server/User Authentication :-The service consumer should verify the server certificate is issued by a trusted provider, is not expired, is not revoked, matches the domain name of the service, and that the server has proven that it has the private key associated with the public key certificate   
Transport Encoding :- SOAP encoding styles are meant to move data between software objects into XML format and back again.  
Authorization :- A web service should authorize its clients whether they have access to the method  or requested resource.  
Schema Validation :- Web services must validate SOAP payloads against their associated XML schema definition XSD.  
Content Validation :- web services need to validate input before consuming it. Content validation for XML input should include:  
Validation against malformed XML entities.  
Validation against XML Bomb attacks.  
Validating inputs using a strong white list.  
Validating against external entity attacks.  



## Slide 78







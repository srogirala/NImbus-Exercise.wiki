###                                              @Config Annotation

```
@Config(url="/pageAddEditGoal/tileEditGoal/sectionEditGoal/goalDetailsForm/_nav?pageId=pageCarePlanSummary")**          
@Button(type = Button.Type.PLAIN)                                                                                          
private String cancel;
```
A class with @Config annotation is used to perform an action on button click. In most cases, the action is to retrieve values via HTTP Rest calls from database (MongoDB), and display on the web page.                                           
In the example shown above, when the button is clicked, the control will be navigated to the specified url.               
nav is the http call for navigation.  
                                                                                    
The possible Actions are: -

•	get for HTTP GET                                                                                                    
•	new for HTTP post                                                                                                
•	update for HTTP update                                                                                            
•	delete for HTTP delete                                                                                                      
•	search for searching                                                                                               
•	nav for navigation                                                                                                
•	process for custom process/ work-flow definitions 
                                                                 
Given an Action, @Config can be used to configure BPM function handler.
```
@Config(url="/p/patient:&amp;lt;!/.m/id!&amp;gt;/_process?fn=_set")
```
In the example above, process is the Action and set is the Function Handler we have configured to execute as a part of this @Config configuration.


**Configs**                                                                                                                  
```
Name	    Type	Default	Description                                                                                                                                                                        
values	   Config[]		
```
```
@Configs({ @Config(url="~/client/org_name/_update"), @Config(url="~/client/org_name/_process?fn=_set&amp;url=/p/cmcase/_search?fn=query&amp;where=cmcase.patientReferred.firstName.eq('&amp;lt;!/.m/patientReferred/firstName!&amp;gt;').and(cmcase.patientReferred.lastName.eq('&amp;lt;!/.m/patientReferred/lastName!&amp;gt;'))"), @Config(url="~/client/org_name/_nav?pageId=vpAdvancedCaseSearch") })                                                                          
 @Button(type=Button.Type.PRIMARY, formReset=false)                                                                                                                                              
private String submit;
```
@Configs is a collection of configuration calls. Multiple calls to the database can be made simultaneously using @Configs, where each call will be represented by @Config.

As shown in the example, when the submit button is clicked, three http calls that are being made viz. update, process, and navigation.

**ConfigConditional:**

ConfigConditional is an extension capability provided by the framework. The annotation is used to conditionally execute @Config calls based on a SPel based condition. This annotation can be triggered for multiple events. Framework provides default event handling for this annotation on StateChange.
```
@ConfigConditional( when = "state == 'Completed'", config = {                                                              
@Config(url="&amp;lt;!#this!&amp;gt;/../state/_update?rawpayload=\"Closed\""), @Config(url="/p/dashboard/_get") })             
private String status;
```
In the above example , whenever there is state change of status and the status is changed to Completed, the Configs will be executed.

## 
###                                                        **QUERY DSL**
Querydsl is an extensive Java framework, which helps with creating and running type-safe queries in a domain specific language that is similar to SQL.                                                                                          
Query DSL supports JPA, JDO, JDBC, Lucene, Hibernate Search, MongoDB, Collections and RDFBean as backends.                
Required dependencies in Maven :                                                                                          
```
<properties>
    <querydsl.version>2.5.0</querydsl.version>
</properties>
 
<dependency>
    <groupId>com.querydsl</groupId>
    <artifactId>querydsl-apt</artifactId>
    <version>${querydsl.version}</version>
    <scope>provided</scope>
</dependency>
 
<dependency>
    <groupId>com.querydsl</groupId>
    <artifactId>querydsl-jpa</artifactId>
    <version>${querydsl.version}</version>
</dependency>
```

**Example Entity :**
```
@Entity
public class Person {
 
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
 
    @Column
    private String firstname;
 
    @Column
    private String surname;
     
    Person() {
    }
 
    public Person(String firstname, String surname) {
        this.firstname = firstname;
        this.surname = surname;
    }
 
    // standard getters and setters
 
}
```
 Querydsl will generate a query type with the simple name QPerson into the same package as Person. QPerson can be used as a statically typed variable in Querydsl queries as a representative for the Person type.

First – QPerson has a default instance variable which can be accessed as a static field:

```
QPerson person = QPerson.person;
```

Alternatively you can define your own Person variables like this:
```
QPerson person = new QPerson("Erich", "Gamma");
```
**Build Query Using JPAQuery:**

JPAQuery query = new JPAQuery(entityManager);

Here entityManager is a JPA EntityManager.

**To retrieve all the persons with the first name “Ogirala” :**
```
QPerson person = QPerson.person;                                                                                          
List<Person> persons = query.from(person).where(person.firstName.eq("Ogirala")).list(person);
```
 The from call defines the query source and projection, the where part defines the filter and list tells Querydsl to return all matched elements.

We can also use multiple filters:
```
query.from(person).where(person.firstName.eq("Subbu"), person.surname.eq("Ogirala"));

 Or:

query.from(person).where(person.firstName.eq("Subbu").and(person.surname.eq("Ogirala")));
```
**To order results in descending order by the surname field:**
```
QPerson person = QPerson.person;                                                                                          
List<Person> persons = query.from(person)                                                                                    
    .where(person.firstname.eq(firstname))                                                                                  
    .orderBy(person.surname.desc())                                                                                               
    .list(person);                                                                                                         
```
**To get Max age from Person:**
```
QPerson person = QPerson.person;                                                                                            
int maxAge = query.from(person).list(person.age.max()).get(0);

```
## **Nimbus Search Filtering:**   
                                                                                                 
Nimbus uses query dsl syntax to construct filtering queries. The framework uses groovy parser to parse the criteria and replace with the required domain name from the library.

Usage Examples:                                                                                                                 
Lets take the example domain named Test with an alias "testdsl".

```
Test.java
@Getter @Setter
@Domain("testdsl")
@Repo(Database.rep_mongodb)
@Execution.Input.Default
@Execution.Output.Default
@ToString
public class Test extends IdString{
	@Ignore
	private static final long serialVersionUID = 1L;
        private String name;
        private Integer age;
        private LocalDate startDate;
}
```
Criteria:

If the requirement is to search for all records that have age between 18 and 21, the criteria will be as below
```
&criteria=testdsl.age.between(1,11)
```

If the requirement is to search for records those have names beginning with 'a' and age between 18 and 21, the criteria is as below :   
```                                                                                                                                                                                                                               
&criteria=testdsl.age.between(18,21).and(testdsl.name.startsWith('a'))
```
If the requirement is to search for records those have names beginning with 'a' or age between 18 and 21, the criteria is as below:          
```                                                                                                                                                                                                                        
&criteria=testdsl.age.between(18,21).or(testdsl.name.startsWith('a'))
```
If the requirement is to search for records that have a start date as today’s date, the criteria is as below:              
```
&criteria=testdsl.startDate.eq(todaydate)
```
Please note that 'todaydate' is a keyword that is used by framework’s groovy parser to parse it to actual date.

**Projection**

The framework provides for support for certain projections.                                                                   
If the requirement is to get the count of records that have a start date as today’s date, the criteria is as below
```
&criteria=testdsl.startDate.eq(todaydate)&projection=count
```

## 

###  Application Setup Infrastructure

![Application-SetUp](http://oi63.tinypic.com/242c221.jpg)

**ZUUL :**
Zuul acts as an API gateway or Edge service. It receives all the requests coming from the UI(Angular App) and then delegates the requests to internal microservices. So, we have to create a brand new microservice which is Zuul-enabled, and this service sits on top of all other microservices. It acts as an Edge service or client-facing service. Its Service API should be exposed to the client/UI. The client calls this service as a proxy for an internal microservice, then this service delegates the request to the appropriate service.

Zuul uses a range of different types of filters that enables us to quickly apply functionality to our edge service. These filters help us perform the following functions: 
```
•	Authentication and Security: identifying authentication requirements for each resource.                              
•	Insights and Monitoring: tracking meaningful data and statistics.
•	Dynamic Routing: dynamically routing requests to different backend..
•	Stress Testing: gradually increasing the traffic.
•	Load Shedding: allocating capacity for each type of request and dropping requests.
•	Static Response handling: building some responses directly.
•	Multiregion Resiliency: routing requests across AWS regions.
```
**Consul :**
Consul is a tool for discovering and configuring services in your infrastructure.
It provides several key features:
```
•	Service Discovery: Clients of Consul can provide a service, such as api or mysql, and other clients can use Consul to discover providers of a given service. Using either DNS or HTTP, applications can easily find the services they depend upon.
•	Health Checking: Consul clients can provide any number of health checks, either associated with a given service ("is the webserver returning 200 OK"), or with the local node ("is memory utilization below 90%"). This information can be used by an operator to monitor cluster health, and it is used by the service discovery components to route traffic away from unhealthy hosts.
•	KV Store: Applications can make use of Consul's hierarchical key/value store for any number of purposes, including dynamic configuration, feature flagging, coordination, leader election, and more. The simple HTTP API makes it easy to use.
```
**Spring Cloud Security:**

The application setup uses Spring cloud security for OAuth 2 authentication of api calls.
OAuth client  sends authentication request to OAuth2 server(Spring cloud security).
OAuth2 server will authenticate the request.

**Hystrix :**

The application setup uses Hystrix for fault tolerance of MicroServices.                                                    
A typical distributed system consists of many services collaborating together.                                               
These services are prone to failure or delayed responses. If a service fails it may impact on other services affecting performance and possibly making other parts of application inaccessible or in the worst case bring down the whole application.
Hystrix provides solutions to help make applications resilient and fault tolerant.
                                        
The Hystrix framework library helps to control the interaction between services by providing fault tolerance and latency tolerance. It improves overall resilience of the system by isolating the failing services and stopping the cascading effect of failures.

**Ribbon Load Balancer ::**

Microservices in the framework uses Ribbon for load balancing.                                                            
We generally create a service discovery like Consul, where each service instance registers when bootstrapped. Consul server maintains a service registry; it maintains all the instances of the service as a key/value map, where the {service id} of your microservice serves as the key and instances serve as the value. Now, if one microservice wants to communicate with another microservice, it generally looks up the service registry using DiscoveryClient and Consul server returns all the instances of the calling microservice to the caller service. Then it was a caller service headache which instance it calls. Here, client side load balancing stepped in. Client side load balancing maintains an algorithm like round robin or zone specific, by which it can invoke instances of calling services. The advantage is  service registry always updates itself; if one instance goes down, it removes it from its registry, so when the client side load balancer talks to the Consul server, it always updates itself, so there is no manual intervention- unlike server side load balancing- to remove an instance.

Another advantage is, as the load balancer is in the client side, you can control its load balancing algorithm programmatically. Ribbon provides this facility, so we will use Ribbon for client side load balancing.

# 












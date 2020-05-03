
# Problem Statement
The following are the problems in the current deployment of this project

 - **Traffic Distribution** - In the current deployment, there is no way to control traffic between different versions of the microservice.
 - **Secure service-to-service communication** - The communication between microservices is not encrypted and thus increasing the security vulnerability of the web application. 
 - **Request Traceability** - The request sent by users is not logged and as a result, debugging becomes very difficult. We need to add functions that tracks the flow of user requests between microservices.
 
# Solution
Service Mesh resolves the issues discussed above. It will provide visibility to developers how microservices are comminicating in a healthy manner. It also enables us to control the load of traffic between different versions of microservices. In addition, it does not require any significant changes in the existing code. 

# Plan
Service mesh technologies like LinkerD, Istio and  Envoy are very popular in the industry. Istio caters to all the above mentioned problems our web application is currently facing. Istio helps reduce the complexity of deployments. It is an open source service mesh that layers transparently onto existing distributed applications. Istio’s diverse feature set lets us successfully, and efficiently, run a distributed microservice architecture. It provides a uniform way to secure, connect, and monitor microservices. Istio makes it easy to create a network of deployed services with load balancing, service-to-service authentication, monitoring, and more, with few or no code changes in service code.

Therefore, we have decided to use Istio service mesh to add the following functionality to our current project.

 - **Traffic Management** - Istio simplifies configuration of service-level properties like circuit breakers, canary rollouts, and staged rollouts with percentage-based traffic splits.
 - **Security** - Secure pod-to-pod or service-to-service communication at the network and application layers.
 -  **Observability** - Istio’s robust tracing, monitoring, and logging features provides deep insights into service mesh deployment. In addition, Istio also offers monitoring features with its custom dashboard providing visibility into the performance of the application and flow of requests.

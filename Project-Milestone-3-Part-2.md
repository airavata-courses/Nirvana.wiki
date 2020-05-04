# Problem Statement
The following are the problems in the assignment-2 deployment of this project.

* **Traffic Distribution**:In the deployment, there was no way to control traffic between different versions of the microservice.
* **Secure service-to-service communication**:The communication between microservices is not encrypted and thus increasing the security vulnerability of the web application.
* **Request Traceability**: The request sent by users was not logged and as a result, debugging becomes very difficult. We need to add functionality that tracks the flow of user requests between microservices.

# Differences from Initial Problem Statement: 
On identifying the problems in the deployment of the project, we aimed at finding solutions to those using Service Mesh. Since our instances were deleted from IU Jetstream, we had to re-implement everything we did in the assignment 2. As a result, we were unable to establish a secure communication between the services. Although, we were able to distribute traffic between the different versions of the microservice and also trace the sent requests.

# Problem Statement Development:
The following are the GitHub issues which were raised:

* https://github.com/airavata-courses/Nirvana/issues/54
* https://github.com/airavata-courses/Nirvana/issues/55
* https://github.com/airavata-courses/Nirvana/issues/56
* https://github.com/airavata-courses/Nirvana/issues/57
* https://github.com/airavata-courses/Nirvana/issues/58
* https://github.com/airavata-courses/Nirvana/issues/59
* https://github.com/airavata-courses/Nirvana/issues/60
* https://github.com/airavata-courses/Nirvana/issues/61
* https://github.com/airavata-courses/Nirvana/issues/62
* https://github.com/airavata-courses/Nirvana/issues/63

The following is the Slack link to our discussion regarding the project development:
https://app.slack.com/client/TT19E0EV7/CTB0YMUP6

# Methodology:
To investigate the problem, we used Istio’s diverse feature set to successfully and efficiently run a distributed microservice architecture. It provided a uniform way to secure, connect, and monitor microservices. Istio made it easy to create a network of deployed services with load balancing, service-to-service authentication, monitoring,  no code changes in the application. For this purpose we used Istio's observability dashboard Kiali to help us understand the structure of our service mesh by inferring the topology, and also provided information about the health of our mesh. 

# Implementation: 
We first started by installing Istio on our Kubernetes cluster. Following are the steps we followed to do so:

1. We first downloaded the latest Istio version.

   $ curl -L https://istio.io/downloadIstio | sh -

2. Then move to the Istio package directory.

   $ cd istio-1.5.2

3. Install the default Istio configuration profile using the following command:

   $ istioctl manifest apply --set profile=demo

4. Add a namespace label to instruct Istio to automatically inject Envoy sidecar proxies when we deploy the 
   application later. This sidecar injection facilitates the inbound and outbound traffic for each service.

   $ kubectl label namespace default istio-injection=enabled

To use the Kiali and Grafana dashboards, we apply the yaml file.

https://github.com/airavata-courses/Nirvana/commit/893b5554b0854816de85f40ba4690b06259b4268

To access the dashboards, we use the following command:
   * $ istioctl dashboard kiali
   * $ istioctl dashboard grafana

Following are the dashboards: 
   * http://149.165.169.122:32000/kiali
   * http://149.165.169.122:31002/?orgId=1

   ![](https://github.com/airavata-courses/Nirvana/blob/master/kiali-dashboard.png)

To login into the dashboards, the following credentials can be used:
   * username: admin
   * password: admin


Once, this was completed we created different versions of the microservice, so that we could manage the traffic between the different versions. All these versions and the communication between them is depicted graphically on Kiali.


# Evaluation: 
To evaluate the Service mesh, we had to generate traffic so as to determine if the functionality was working. We did that using JMeter and Postman to fire the requests to the services.
 ![](https://github.com/airavata-courses/Nirvana/blob/master/services.png)
 ![](https://github.com/airavata-courses/Nirvana/blob/master/kiali3.png)
 ![](https://github.com/airavata-courses/Nirvana/blob/master/kiali1.png)
 ![](https://github.com/airavata-courses/Nirvana/blob/master/kiali4.png)

# Conclusions and Outcomes: 
The implementation of Istio added the Traffic management functionality to the project. By creating different versions of the services, we could split the traffic percentage-based amongst the versions. Istio also added observability to the project. All the services, their different versions, request flow and also the health of each of the services could be observed and monitored on the Kiali dashboard.With the injection of the side-car, we did not to make any changes to the code since all the requests inbound and outbound from the service would be handled by this side-car. 


# Team Member Contributions: 
For the successful completion of this project, each of the members contributed equally. We had the various tasks divided amongst us and had issues assigned. With equal enthusiasm we discussed on how we would go about the project. 
Following are the issues and tasks assigned to each team member:

Juhi:
* https://github.com/airavata-courses/Nirvana/issues/58
* https://github.com/airavata-courses/Nirvana/issues/60
* https://github.com/airavata-courses/Nirvana/issues/62
* https://github.com/airavata-courses/Nirvana/issues/63

Nahush:
* https://github.com/airavata-courses/Nirvana/issues/58
* https://github.com/airavata-courses/Nirvana/issues/59
* https://github.com/airavata-courses/Nirvana/issues/60
* https://github.com/airavata-courses/Nirvana/issues/61

Raj:
* https://github.com/airavata-courses/Nirvana/issues/54
* https://github.com/airavata-courses/Nirvana/issues/55
* https://github.com/airavata-courses/Nirvana/issues/56
* https://github.com/airavata-courses/Nirvana/issues/58
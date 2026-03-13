# Cloud Native Architecture

Cloud native practices empower organizations to develop, build, and deploy workloads in computing environments (public, private, and hybrid cloud) to meet their organizational needs at scale in a programmatic and repeatable manner.

Cloud native architecture is a design approach that focuses on building and running applications that fully leverage the advantages of cloud computing. It emphasizes scalability, flexibility, and resilience by utilizing microservices, containerization, and orchestration tools.

![Monolithic vs Microservices](images\microservice-and-monolithic-architecture.png)

## Characteristics of Cloud Native Architecture

1. **High level of automation**: Cloud native applications are designed to be automated, allowing for continuous integration and continuous deployment (CI/CD) pipelines, which enable faster development and deployment cycles.
2. **Self Healing**: Cloud native applications are designed to be resilient and can automatically recover from failures without human intervention.
3. **Scalable**: Cloud native applications can scale up or down based on demand, allowing for efficient resource utilization and cost savings.
4. **Cost-effective**: Cloud native applications can be more cost-effective than traditional applications, as they can take advantage of cloud resources and pay only for what they use.
5. **Easy to maintain**: Cloud native applications are designed to be modular and loosely coupled, making them easier to maintain and update over time.
6. **Secure by default**: Cloud native applications are designed with security in mind, utilizing best practices such as encryption, access control, and vulnerability scanning to protect against threats.

The twelve-factor app is a methodology for building cloud native applications that emphasizes best practices for building and deploying applications in a cloud environment.


## Autoscaling

Autoscaling is a key feature of cloud native architecture that allows applications to automatically adjust their resources based on demand. This means that as traffic increases, the application can scale up to handle the load, and as traffic decreases, it can scale down to save resources and reduce costs.

Autoscaling can be achieved through various mechanisms, such as horizontal scaling (adding more instances of the application) or vertical scaling (increasing the resources of existing instances). Cloud providers typically offer autoscaling services that can be configured to meet the specific needs of an application.

![Autoscaling](images\scaling.png)


## Serverless

Serverless computing is a cloud native architecture pattern that allows developers to build and run applications without having to manage the underlying infrastructure. In a serverless model, the cloud provider automatically provisions, scales, and manages the infrastructure required to run the application.

Serverless applications are typically built using functions as a service (FaaS) platforms, which allow developers to write and deploy individual functions that can be triggered by events such as HTTP requests, database changes, or message queues. This approach allows for greater flexibility and scalability, as the application can automatically scale up or down based on demand without the need for manual intervention.

CloudEvents is a specification for describing event data in an common way.


## Open Standards

Open standards play a crucial role in cloud native architecture by promoting interoperability and avoiding vendor lock-in. By adhering to open standards, organizations can ensure that their applications can run on any cloud platform or infrastructure without requiring significant changes.

An Example is the Open Container Initiative (OCI), provides two standards that define how to build and run containers. The image-spec defines how to build and package a container image, while the runtime-spec defines the configuration, execution, and lifecycle of containers. A more recent is Distribution-spec, which provides a standard for distributing content, including container images.


## CNCF Graduation Criteria

The Cloud Native Computing Foundation (CNCF) has established a set of graduation criteria for projects that want to be recognized as mature and stable. 

The project maturity levels are as follows:
1. **Sandbox**: This is the initial stage for projects that are still in development and may not yet be stable or production-ready. Sandbox projects are typically experimental and may not have a large user base.
2. **Incubating**: This stage is for projects that have shown promise and have a growing user base, but may still be undergoing significant changes and may not yet be fully stable. Incubating projects are typically in the early stages of adoption and may require additional development and testing before they can be considered production-ready.
3. **Graduated**: This is the highest stage of maturity for CNCF projects. Graduated projects have demonstrated stability, a large and active user base, and a strong commitment to open source principles. Graduated projects are considered production-ready and are widely adopted in the industry.
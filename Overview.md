The platform is designed to benchmark Linked Data systems on a cluster. It comprises several components that are designed as [Docker containers](https://www.docker.com/what-docker). The following figure shows an overview over the (simplified) architecture of the platform.

![component diagram](http://139.18.2.164/mroeder/hobbit/Components_diagram.png)

The different colors in the figure show the different parts of the platform. The blue components are the platform components that offer its main functionality. The orange components belong to a benchmark and are only instantiated if the benchmark is running. The grey component is the system that is benchmarked by the orange benchmark. Note that even if the overview picture shows the system as a single component, it might comprise multiple distributed components.

Internally, the platform is written in Java and its communication is based on [RabbitMQ](http://www.rabbitmq.com/). However, the benchmarks and benchmarked systems can be written in any language as long as a) they are able to communicate with the platform and b) they are available as Docker containers.

## Workflow of a benchmark

A typical workflow of a benchmark is shown in the following sequence diagram. Note that the workflow of single benchmarks can differ from this since the platform has only some basic requirements for a benchmark to be executed.

![sequence diagram](http://139.18.2.164/mroeder/hobbit/Sequence_diagram.png)

It can be seen that the 
* [General questions](FAQ#general-questions)
    * [Registration and Login](FAQ#rRegistration-and-login)
* [Platform Setup questions](FAQ#platform-setup-questions)
* [Implementation questions](FAQ#implementation-questions)
    * [Communication](FAQ#communication)
    * [Creation of Docker containers](FAQ#creation-of-docker-containers)

# General questions

## Registration and Login

#### I always get "Retry later" when accessing git.project-hobbit.eu

You might be logged in as guest. Please go to https://master.project-hobbit.eu/, logout, go back to https://git.project-hobbit.eu/ and login again.

# Platform Setup questions

#### A component with a mounted volume does not work correctly

Depending on the file system on which the platform is being deployed has Docker might need additional privileges to mount directories correctly. This is described in #25 and might not only affect the Virtuoso container.

#### Keycloak JDBC error

Keycloak prints a JDBC error because it can not connect to its database. Please have a look at #26.

# Implementation questions

## Communication

#### Do I need to use RabbitMQ for my benchmark?
You need to use RabbitMQ to communicate with the platform. However, the communication between the components of your benchmark or the benchmark and your system can be based on other technologies as well.

## Creation of Docker containers

#### How can I manage my containers to share volumes?
Mounting and sharing volumes is not supported at the moment. Shared data has to be sent via network (e.g., as described in https://github.com/hobbit-project/platform/wiki/Transferring-mimicked-data)

#### How can I configure the ports that are forwarded?
Port forwarding is neither necessary nor helpful inside the platform. All created containers will be located in the same virtual network. They can see all ports of each other and can connect with using the container name as host name.

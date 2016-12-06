Every system that should be benchmarked on the Hobbit platform needs to be uploaded to it. This uploading comprises several steps. Note that a user profile is necessary to have the right to upload something to the platform.

The first step before uploading something is to develop an adapter for the system so that it fits into the platform and is able to interact with the benchmark with which it should be benchmarked. The general developing of the adapter is [described here](Develop a system adapter).

The second step is the creation of a project in the [gitlab instance](http://git.project-hobbit.eu) of the platform. For that you can use the same account as for the platform itself.

The final step is to push the Docker image to the git project as [described here](System docker image).

After creating a git project, you need to put the meta data describing your system into a file called `systems.ttl` and push it to the git project. The format of the file is [described here](System meta data file).
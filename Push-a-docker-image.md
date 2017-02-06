For uploading a system or a benchmark to the platform its Docker container image(s) need to be available to the platform. Thus, it needs to be uploaded to a Docker repository which can be accessed by the Hobbit platform. If the image is not uploaded to an official repository, our gitlab can be used to upload the image.

## Pushing a single image

Let's assume we have a system called `MySystem` and a Hobbit user profile with the name `MaxPower`. We already created a git project for our system in the Hobbit gitlab (with the same name as our system). We build the image with the command
```
docker build -t git.project-hobbit.eu:4567/maxpower/mysystem .
```
It can be seen, that the address of the Hobbit gitlab is part of the image name as well as the name of the project to which we would like to upload the image. Note that the letters should be lowercased even if the real user name and project name include upper case letters. Additionally, it might create problems to use names with non alphanumeric characters.

After the successful building, the image can be pushed to the git project
```
docker login git.project-hobbit.eu:4567
docker push git.project-hobbit.eu:4567/maxpower/mysystem
```

**Note** that the even if a system image has been used for the example the uploading of benchmark images works in the same way.

## Pushing multiple images

It is possible to upload multiple images. This is needed for uploading a benchmark or in cases in which a benchmarked system comprises more than a single Docker container. Please note that Gitlab follows a "one image per project" philosophy. That means that for every Docker image, a new git project has to be created.
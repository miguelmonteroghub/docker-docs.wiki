**Image**
* Is a template to create a container. You can create a container or many containers from an image.
* An Image can have one or many layers as illustrated below. Each layer has its own file system. 
![](https://learning.oreilly.com/library/view/learn-docker-/9781788997027/assets/7f8b4c2b-6a02-44d2-96a7-405790368235.jpg)
* **Three ways of creating an Image:**
1. Build a new container from an existing image and save the new changes into a new image.
   * **Example:** docker container run -it --name alpine-container alpine /bin/sh
   * The above command will create an image in an interactive way. using the -it options
   * -i = interactive. t = attach a terminal to the screen
2. Use a Dockerfile. This is the prefer way of creating the image.
3. Import an image into your system from a tarball.
   * **Example 1:** docker image load -i ./backup/my-alpine.tar
   * **Example 2:** docker image save -o ./backup/my-alpine.tar my-alpine
* **View Image Layers**
   * docker image history alpine
 
  
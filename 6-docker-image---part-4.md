**Image Best Practice**
* Use a .dockerignore file.
* Avoid installing unnecessary packages into the file system of the image.
* Use multistage builds to keep the image small. The image should contain the absolute minimum needed to run your application.
* Containers are ephemeral because they can be stopped and destroyed. That means, a new container must be built with minimum configuration. So, try to minimize the time that is needed to initialize or terminate the application running inside a container. 
* Try to keep the number of layers that make up your image small. Remember that each line that starts with a keyword, such as FROM, COPY, or RUN, creates a new layer inside the image. The following lines generate 3 layers:
  * RUN apt-get update
  * RUN apt-get install -y ca-certificates
  * RUN rm -rf /var/lib/apt/lists/*
  * We could improve the process by using this approach:
    * RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
  * Notice that the improved version is just concatenating 3 RUN expressions into one. 
* It is important to keep your image small. The reasons are as fallows:
  1. Reduce the time and bandwidth needed to download the image from a registry.
  2. Reduce the amount of disk space needed to store a copy locally on the Docker host.
  3. Reduce the memory needed to load the image.
  4. 
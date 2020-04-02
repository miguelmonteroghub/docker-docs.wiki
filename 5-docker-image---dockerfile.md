**Dockerfile**
* You can build an image the following ways:
  * docker image build -t my-centos .
  * docker image build -t my-centos -f Dockerfile .
  * Notice the . at the end. That means, the builder will find the file Dockerfile in the current directory. We only need the -f option if the file Dockerfile has a different name or is located in a different directory.
* Building Big Image(Bad Practice to avoid)
  * It is best practice to keep your images small. Take a look at the **Dockerfile** below and notice how the resulting file will generate an image that is too big:
    * FROM alpine:3.7
    * RUN apk update && apk add --update alpine-sdk
    * RUN mkdir /app
    * WORKDIR /app
    * COPY . /app
    * RUN mkdir bin
    * RUN gcc -Wall hello.c -o bin/hello
    * CMD /app/bin/hello
  * **Build the image:** docker image build -t hello-world .
  * **Notice the following:**
    1. The image size = 178 MB. That is too big for an application that only prints Hello, world to the console.
    2. The image size is too big because it has the tools to compile and link the application from the source code.
    3. It is better to have only the resulting binary in the image and exclude the SDK.
* **Multistage Dockerfile**
  * Building a multistage Dockerfile allows you to build small images.  See improved Dockerfile below:
    * FROM alpine:3.7 AS build
    * RUN apk update && apk add --update alpine-sdk
    * RUN mkdir /app
    * WORKDIR /app
    * COPY . /app
    * RUN mkdir bin
    * RUN gcc hello.c -o bin/hello
    * FROM alpine:3.7
    * COPY --from=build /app/bin/hello /app/hello
    * CMD /app/hello
  * **Build the image:** docker image build -t hello-world-small .
  * **Note the following:** 
    1. The Dockerfile is broken down into two stages. The first stage uses a build alias to only compile the application.
    2. The second stage then uses the same base image alpine:3.7, without installing the SDK. It only copies the binary from the build stage, using the --from parameter, into this final image.
    3. The approach results in building a small image.
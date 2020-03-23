**Dockerfile**
* You can build an image the following ways:
  * docker image build -t my-centos .
  * docker image build -t my-centos -f Dockerfile .
  * Notice the . at the end. That means, the builder will find the file Dockerfile in the current directory. We only need the -f option if the file Dockerfile has a different name or is located in a different directory.
* Building Big Image(Bad Practice to avoid)
  * It is best practice to keep your images small. Take a look at the Dockerfile below and notice how the resulting file will generate an image that is too big:
    * FROM alpine:3.7
    * RUN apk update && apk add --update alpine-sdk
    * RUN mkdir /app
    * WORKDIR /app
    * COPY . /app
    * RUN mkdir bin
    * RUN gcc -Wall hello.c -o bin/hello
    * CMD /app/bin/hello
  *
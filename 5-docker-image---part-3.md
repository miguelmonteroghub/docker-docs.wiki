**Dockerfile**
* You can build an image the following ways:
  * docker image build -t my-centos .
  * docker image build -t my-centos -f Dockerfile .
  * Notice the . at the end. That means, the builder will find the file Dockerfile in the current directory. We only need the -f option if the file Dockerfile has a different name or is located in a different directory.
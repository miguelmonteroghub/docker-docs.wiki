**Image Commands:**
* Download Image
  * docker image pull node
* Build Image
  * **Example:** docker image build –t nginx-sample:0.1 .
  * -t = tag name. Dir = The directory where the docker file is located. The period at the end of command means
      the present working directory where docker will find the Dockerfile.
  * The process above builds the image only locally


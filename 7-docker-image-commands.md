**Image Commands:**
* Download Image
  * docker image pull nginx
* Build Image
  * Use sample file below:
    * FROM nginx
    * ENV nginx_html_content_destination /usr/share/nginx/html
    * VOLUME ${nginx_html_content_destination}
    * COPY hello.html ${nginx_html_content_destination}
  * **Example:** docker image build –t nginx-sample:0.1 .
  * -t = tag name. The period at the end means the current working directory where docker will find the Dockerfile.
  * The process above builds the image only locally
* Promote Image to public registry:
  1. docker login -u mmontero2006 -p <my secret password>
  2. Tag Image:
   * docker tag 7e7ca88a3eb1 mmontero2006/nginx-sample:1.0
  3. Push Image to Docker Hub:
   * docker push mmontero2006/nginx-sample:1.0
* Run an Image:
  * docker run --name webserver -p 80:80 -d 7e7ca88a3eb1
* Remove Image:
  * docker rmi imageId
  * docker rmi -f 272424b276e6 --> force remove the image
* List All Images:
  * docker image ls
* Inspect Image:
  * docker inspect jenkins


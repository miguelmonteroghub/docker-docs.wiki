**DockerFile**
* You can create an image from a Dockerfile.  See sample below:
  * FROM python:2.7
  * RUN mkdir -p /app
  * WORKDIR /app
  * COPY ./requirements.txt /app/
  * RUN pip install -r requirements.txt
  * CMD ["python", "main.py"]
* **Note the following about the above Dockerfile:**
 1. The Dockerfile has 6 lines and each line has a layer in the resulting image.
 2. The **FROM** is your base layer and is always the lower layer in the stack.
 3. 

  
  

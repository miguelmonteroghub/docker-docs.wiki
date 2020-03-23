**DockerFile**
* You can create an image from a Dockerfile.  See sample below:
  * FROM python:2.7
  * RUN mkdir -p /app
  * WORKDIR /app
  * COPY ./requirements.txt /app/
  * RUN pip install -r requirements.txt
  * CMD ["python", "main.py"]
* The above Dockerfile has six lines. Each line in the file has a layer in the resulting image. The FROM is your base layer and is always the lower layer in the stack.
  
  

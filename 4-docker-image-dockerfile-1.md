**DockerFile**
* You can create an image from a Dockerfile.  See sample below:
  * FROM python:2.7
  * RUN mkdir -p /app
  * WORKDIR /app
  * COPY ./requirements.txt /app/
  * RUN pip install -r requirements.txt
  * CMD ["python", "main.py"]
* **Note the following about the above Dockerfile:**
 1. The Dockerfile has 6 layers because each line represents a layer in the resulting image.
 2. The **FROM** is your base layer and is always the lower layer in the stack.
 3. The **RUN** command is used to create a directory
 4. The **WORKDIR** defines the context or folder used when the container runs.
 5. The **COPY** command will copy the file to the /app directory.
 6. The **CMD** command tells docker how to start the process inside the container. You can also use a combination of
   CMD and ENTRYPOINT as below:
     * FROM alpine:latest
     * ENTRYPOINT ["ping"]
     * CMD ["8.8.8.8", "-c", "3"]
     * The above then results in this call when the container runs: ping 8.8.8.8 -c 3. ENTRYPOINT defines the command and CMD defines the parameters of the command.


  
  

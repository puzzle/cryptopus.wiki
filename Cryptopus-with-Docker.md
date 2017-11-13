Follow these steps in order to get a working Docker image with Cryptopus:

1. ​[Install Docker](https://docs.docker.com/engine/installation/ubuntulinux/)        
2. Build Docker image: `docker build -t cryptopus`  
3. Run Docker container: `docker run -it --rm --name cryptopus -p 3000:3000 cryptopus`  
4. Execute rake: `docker exec cryptopus rake db:migrate`    

Now your service is up and running. To confirm, visit [localhost:3000](http://localhost:3000)
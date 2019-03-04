Welcome to the aspnetcore-docker-demo wiki!

To build web docker image use docker build --rm -t web:latest .

docker run -d -p 5000:80 web:latest
docker exec -it <container-id> /bin/bash
docker logs --follow <container-id>


Expose port - https://stackoverflow.com/questions/41709354/docker-ip-for-windows
route -p delete 172.0.0.0


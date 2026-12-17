# code to Dockerfile version

FROM ubuntu:24.04

LABEL maintainer="Your Name"
LABEL description="Apache2 Web Server"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y apache2 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

COPY . /var/www/html/

EXPOSE 80

CMD ["apachectl", "-D", "FOREGROUND"]

-----

# dockr build

cd webson

docker build -t websongs:version2 .
docker images
docker run -d -p 8080:80 --name my-container websongs:version2

curl http://localhost:8080

---

# docker push 
docker tag websongs:version2 toelwinmyintskipbox/websongs:version2

---
# if already repo
docker push toelwinmyintskipbox/websongs:verson2
---

# kubernate deploy run test yaml

kubectl create deployment websongs --image=toelwinmyintskipbox/websongs:version1 --replicas=4 --dry-run=client -o yaml > websongsv1.yaml
kubectl apply -f websongs.yaml
kubectl port-forward deployments/websong 8080:80

curl http://localhost:8080

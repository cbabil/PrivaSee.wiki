### Pre-requisites

Before using PrivaSee, ensure that you have the following prerequisites met:
* Docker. PrivaSee will deploy a docker container. Make sure docker is install on your system
* Docker Compose. PrivaSee uses docker-compose to start its respective containers


### Using PrivaSee

To run the PrivaSee dashboard:

```
make run-frontend
```

To access the dashboard, point your browser to:

```
http://<ip address or dns name>:15000/
```

Cleaning up
To clean the PrivaSee environment:

```
make clean-frontend
```



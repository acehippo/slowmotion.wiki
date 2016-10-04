### docker-compose.yml
```yml
mongo:
  image: "mongo:3"
  restart: always
  environment:
    - TZ=Asia/Seoul

elasticsearch:
  image: "elasticsearch:2.3"
  command: "elasticsearch -Des.cluster.name='graylog'"
  restart: always
  environment:
    - TZ=Asia/Seoul

graylog:
  image: graylog2/server
  restart: always
  environment:
    - TZ=Asia/Seoul
    - GRAYLOG_WEB_ENDPOINT_URI=https://neptune-graylog.cloudpi.net/api
  links:
    - mongo:mongo
    - elasticsearch:elasticsearch
  ports:
    - 9000
    - "12201/udp"
    - "1514/udp"
```
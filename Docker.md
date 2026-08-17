# 部署MySQL​
```​
docker run -d \​
  --name mysql \​
  -p 3307:3306 \​
  -e TZ=Asia/Shanghai \​
  -e MYSQL_ROOT_PASSWORD=123 \​
  mysql:8​
​```

# Docker

## Notes

```
mvn package
mvn docker:build
docker run -d --restart=always \
        --name=offline-frontpage-demo \
        -e "SPRING_PROFILES_ACTIVE=prod" \
        -e "JAVA_OPTS=-Xmx320m -Xss32m" \
        -p 8090:8080 \
        -t mrts/offline-frontpage-demo
docker logs -f offline-frontpage-demo
```
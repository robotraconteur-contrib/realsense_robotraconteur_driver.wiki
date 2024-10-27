```
docker buildx build --push --platform linux/amd64,linux/arm64 -t wasontech/realsense-robotraconteur-driver --tag wasontech/realsense-robotraconteur-driver:0.2.0 .
```

May need to run once:

```
docker buildx create --name mybuilder --use
```
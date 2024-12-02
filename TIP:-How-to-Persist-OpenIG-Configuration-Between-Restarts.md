OpenIG stores its configuration data in `/usr/local/openig-config` directory. If you need to customize OpenIG configuration and need OpenIG Docker contaner to load it, mount your local folder to the OpenIG docker image

With `docker-compose.yaml` file

```yaml
services:
  openig:
    image: openidentityplatform/openig:latest
    volumes:
      - ./openig-config:/usr/local/openig-config/config
    ports:  
      - "8080:8080"
```

With `docker run` command:

```
docker run -h openig-01.domain.com \
    -p 8080:8080 \
    --name openig-01 \
    -v ./openig-config:/usr/local/openig-config/config \
    openidentityplatform/openig
```

See also
 * [[How To Protect Web Services with OpenIG]]
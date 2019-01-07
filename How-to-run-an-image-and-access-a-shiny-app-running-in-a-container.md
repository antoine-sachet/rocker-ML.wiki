## Run an image

`docker run -d --rm -e PASSWORD=pwd_rstudio -p 8787:8787 --name rocker-tm asachet/rocker-tidymodels`

Using `-d --rm` creates a detached ephemeral container which gets deleted when stopped.

Access rstudio in your browser at `<container ip>:8787`. The container ip can be found using `docker-machine ip default` or `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' rocker-tm`.

Stop the container with `docker stop rocker-tm`. This will also delete the container if the `--rm` flag was used.

If you run the image without `--rm`, the container is not deleted and can get restarted with `docker start rocker-tm`.

## Map a volume with `-v`

`docker run -d -e PASSWORD=pwd_rstudio -p 8787:8787 -v ~/Projects:/home/rstudio/Projects --name rocker-tm asachet/rocker-tidymodels`

## Access a shiny app running in the container

To access a shiny app running in the container (e.g. a `shinystan` dashboard), you need to expose the right port and set the shiny server to listen on all interfaces.

1) Set the shiny port in rstudio (to any high port):

`options(shiny.port = 9999)`

2) Set the host in rstudio to "0.0.0.0" which makes the shiny server listen on all interfaces. The default "127.0.0.1" will only listen to the localhost interface so the app won't be accessible from outside the container.

`options(shiny.host = "0.0.0.0")`

3) Expose the port when running the image with `-p 9999:9999` (in addition to `-p 8787:8787`)

4) `runApp` (and by extension `launch_shinystan`) will now use the host and port specified. Access the app running in the container at `<container ip>:9999`.
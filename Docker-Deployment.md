# Makefile
The repository contains a Makefile with many useful operations. Some are highlighted below, but for a full overview, see [the Makefile itself](https://github.com/GEWIS/gewisweb/blob/master/Makefile).

# Development
Clone the repository and copy `.env.dist` to `.env`. You can adjust the environment variables that are passed to the Docker container here.

To run the development version you can use `docker-compose up -d`. If you made changes you can also use `make rundev`. This will rebuild the docker images with the changes you made and deploy these.

You can also run a version of the production images locally using `make runprod`.

# Managing dependencies
To update dependencies (composer.lock, package-lock.json) and to renew the stylesheet, you can run `make update`. There also exist seperate make actions for these.

# Managing images
To renew all images, run `make all`. You can also only renew the production or development images using `make prod` and `make dev` respectively. The first time you can one of these commands, Docker may ask for credentials for the GEWIS image server.

# Deploying in Portainer
Portainer sadly does not accept the `.env` file, so you need to use the commented out environment variables in `docker-compose.yml`. Just copy the main compose file and deploy this in Portainer as a stack.

To renew the image used by Portainer, stop (**do not delete or you will delete the volumes as well**) the stack. Then go to images and delete the image that you want to renew. When you start the stack again, Portainer will pull the fresh image.
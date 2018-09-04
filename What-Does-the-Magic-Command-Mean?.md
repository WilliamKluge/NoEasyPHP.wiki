Let's break down the command given to you [here](https://github.com/WilliamKluge/NoEasyPHP/wiki/Setting-up-the-Docker-Environment#our-magic-command).

* `docker` This is what tells the system that we want to run docker. Without this the rest of the command would just be gibberish.
* `run` Tells docker that we want to run a container.
* `--rm` Tells docker to clean up when the container exits. This means that any changes you make inside the docker system will not persist once you shut the container down.
# Basic Docker Usage
### How to See what Containers are Running
You can see what containers are running with the `docker ps` command.
### How to Stop a Container
To stop a container, find its name with `docker ps`, then run `docker stop container_name`
### How to Kill a Container
If something goes terribly wrong you may need to forcibly halt a container. This should only be done as a last resort, stopping a container is much safer. But if it is needed, just find the name of the container with `docker ps` then run `docker kill container_name`.
### Where to find error messages
Any error messages can be found in the terminal window where you launched your docker container. The command that I gave you to run an extremely verbose container, so it will tell you absolutely everything going on. You may need to scroll through some of the history to find the error, so try to look at the terminal window directly after an error occurs to make finding it easier.
### Finding the IP Address of Your Docker Container (Windows Only)
Mac OS X is a good operating system, do you don't need to do anything extra here. However, due to Windows being bad you need to take some extra steps. You need to look at the top of your docker quick-start terminal when you started it and use the IP there. You will still use port 8080, but instead of `127.0.0.1` use whatever docker had at the top of that window.

# Common Errors and How to Fix them
If your error is not listed here, feel free to edit the page with the fix and open a pull request. If you are not able to find a solution contact me at klugewilliam@gmail.com and we can work to fix it together.
### `Bind for 0.0.0.0:8080 failed: port is already allocated.`
This happens if the Docker container is already running and you tried to start it again. If you're trying to start the container then you're good to go, it is already started. If you need to restart the container, just stop it and then you should be able to start it again.
### `the system cannot find the file specified machines\config.json` (Windows) ([fixed with this SO post)](https://stackoverflow.com/a/40053284/7810045)
This happens if your configuration for the default Docker VM got messed up. To fix it you will have to remove the VM and start again. Do this by executing the following steps:
* run `docker-machine rm -f default`
* Open the virtualbox GUI and make sure that there isn't a VM that corresponds with that old "default" VM, just in case. If there is, manually delete it from there.
# Common Errors and How to Fix them
If your error is not listed here, feel free to edit the page with the fix and open a pull request. If you are not able to find a solution contact me at klugewilliam@gmail.com and we can work to fix it together.

## `Bind for 0.0.0.0:8080 failed: port is already allocated.`
This happens if the Docker container is already running and you tried to start it again. If you're trying to start the container then you're good to go, it is already started. If you need to restart the container, just stop it and then you should be able to start it again.
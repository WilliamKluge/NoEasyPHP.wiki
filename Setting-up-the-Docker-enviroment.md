# Our Magic Image
We will be using [this](https://hub.docker.com/r/fauria/lamp/) Docker image that has everything we need for our LAMP stack. A prerequisite for this guide is to have Docker already set up on your computer, but make sure you have also run ```docker login``` on your command line (Terminal on OS X or Command Line on Windows) or else you will not be able to continue with this guide.

# Our Magic Command
There are a few commands we can run to get our container running, but we will be using the following:
```
docker run --rm -p 8080:80 -e LOG_STDOUT=true -e LOG_STDERR=true -e LOG_LEVEL=debug -v /my/local/data/directory:/var/www/html fauria/lamp
```
This will get a Docker container running our machine that will forward any data sent to port 8080 on your local machine to port 80 (HTTP) in Docker. It will also link `/my/local/data/directory` that exists in our computer to `/var/www/html` that exists in our Docker container. `/var/www/html` is the directory that our container's Apache server will look to for what to send to the website's users. Any changes made to files within `/my/local/data/directory` will be automatically shared with our container without any restart required.

# Setting up `/my/local/data/directory`
## Mac OS X and Linux
### A Bit of Background Knowledge
Because OS X and Linux are both based on Unix, their steps are all the same. As you progress as a developer you will notice that Windows does not support many things that OS X does. This is not because the developer of the software you want or Apple did anything special to make that happen, it's because Linux and OS X were both born from the same thing: Unix.
### Actually Setting Things Up
Create a new folder wherever you want your project to live. If you want to be cool you can do this via the command line with the following command: `mkdir ~/git/MyPHPProject`. If you did that then that's all you need to do, if you're lazy just run `docker run --rm -p 8080:80 -e LOG_STDOUT=true -e LOG_STDERR=true -e LOG_LEVEL=debug -v ~/git/MyPHPProject:/var/www/html fauria/lamp` and you're done. 
## Windows
* Create a folder wherever you want your project to live. In Windows this is easiest to do from the regular user interface. 
* Now click into the folder, right click the address on the top of your file explorer window, and copy the path. 
* Open a text editor and paste your path in. Replace `C:\` with `//c/` and replace any `\`s with `/`s.
* Now paste in the command I gave above, replace `/my/local/data/directory` with the path you just edited. Copy and paste the edited command into your terminal and run it. That's all folks!
## A Small Note for Quality of Life
You probably want to save your Docker command to a file so that it can be easily used later. Or, if you're cool, make it into a [bash](https://linuxconfig.org/bash-scripting-tutorial) or [batch](https://www.tutorialspoint.com/batch_script/) script for OS X and Windows respectively.

# What's next?
Just throw your PHP files in ~/git/MyPHPProject and you'll see them on `127.0.0.1:8080`. That's it!

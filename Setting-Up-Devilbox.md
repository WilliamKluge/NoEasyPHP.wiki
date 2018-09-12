# Introduction

To know exactly what you'll be downloading, please check out [What will we be Setting Up?](https://github.com/WilliamKluge/NoEasyPHP/wiki/What-will-we-be-setting-up%3F).

I will be giving a TL;DR style of the setup guide specific to our use case. However, if you would prefer to follow a more verbose guide or if this guide is not working for you the [Devilbox documentation](https://devilbox.readthedocs.io/en/stable/getting-started/install-the-devilbox.html) is absolutely fantastic. I recommend that everyone at least try to follow their guide, but I know it is a little intimidating so I made this abridged version here.

This guide will assume you are running all commands in the directory where you are keeping devilbox unless specified otherwise.

# Installation
## Download the Devilbox
This part is fairly simple. In your favorite command line tool (probably Terminal on Mac and Command Prompt on Windows), `cd` (change directory) to the directory where you want Devilbox to live. When there, just run `git clone https://github.com/cytopia/devilbox` and you will get the most recent version of Devilbox.

## Create your .env file
### What is this?
This file tells Devilbox everything you want to run and how it should be set up. Essentially, this is the main place where we can control how Devilbox behaves.
### How to set it up
1. `cd` into the devilbox directory (if you still have the window open where we downloaded devilbox, just run `cd devilbox`
2. `cp` (`copy` on Windows) the example env file into one we will actually use. `cp env-example .env` Windows users can skip the rest of these steps.
3. Find your user id and your group id. Do this by running `id -u` and `id -g` (take note of these numbers)
4. Open your .env file in your favorite command line text editor.*
5. Edit the variables `NEW_UID` and `NEW_GID` to match the output of the two commands we just ran.

*The .env file is hidden, so unless you change your system configuration it will not show up in Finder or File Explorer. That means you have to edit in a command line text editor, such as `nano` on OS X and Linux or `edit` on Windows.

## Starting the Devilbox
Just run `docker-compose up`.

Congratulations! If you made it this far Devilbox is now able to run on your computer. We aren't done with everything yet, but we're close. Go ahead and check out `127.0.0.1` to see Devilbox's amazing command center! This page will tell you everything about your current setup.

# Setting up a Project in Devilbox
Devilbox makes this ridiculously easy.
1. Create a new project folder in Devilbox's data directory. You can do this in your file explorer, or from a command line. On Mac, just run `mkdir data/www/my-project`.
2. Create a htdocs folder in the folder you just made. *This is where you put all of the files for Devilbox to serve. This is where your website's code lives*. Again, do this in a file explorer or `mkdir data/www/my-project/htdocs`
3. Create a DNS entry for your project. Going to `127.0.0.1` all the time is pretty lame, right? And what if you want more than one website running on your machine at a time? Are you supposed to start/stop your webserver all the time or run multiple instances manually?! No! That's boring! Devilbox will automatically create a domain name for any local project you create, we just need to tell our computers what is going on. For information on how to do this, just check out the section in [the official Devilbox documentation](https://devilbox.readthedocs.io/en/stable/getting-started/create-your-first-project.html#step-4-create-a-dns-entry). After you do this step, you can visit the project on `my-project.loc`, much cooler than 127.0.0.1.

Alright, you're done! Unless you want to get into some more advanced things, your Devilbox environment is all set up (but remember that you need to start Devilbox if it is ever closed)! Go ahead and start developing. If you have any issues, please check out [Tips and Tricks for Using Devilbox in a Web Development Environment](https://github.com/WilliamKluge/NoEasyPHP/wiki/Tips-and-Tricks-for-Using-Devilbox-in-a-Web-Development-Environment)

<br/>

#### Information about this page
This page contains information tested and verified as valid on the following platforms:

macOS High Sierra 10.13.5 (17F77)
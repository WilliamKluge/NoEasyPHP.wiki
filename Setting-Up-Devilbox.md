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
2. `cp` (copy) the example env file into one we will actually use. `cp env-example .env`
3. Find your user id and your group id. Do this by running `id -u` and `id -g` (take note of these numbers)
4. Open your .env file in your favorite text editor.
5. Edit the variables `NEW_UID` and `NEW_GID` to match the output of the two commands we just ran.

## Starting the Devilbox
Just run `docker-compose up`.

This page contains information tested and verified as valid on the following platforms:

macOS High Sierra 10.13.5 (17F77)
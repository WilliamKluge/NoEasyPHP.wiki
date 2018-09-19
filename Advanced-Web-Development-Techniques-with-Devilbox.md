# Introduction
To give everyone a fair warning, this page includes using tools far outside the scope of classes that use EasyPHP. Using things from this section will become difficult at times, but will produce a result that you can be truly proud of. Knowledge from this page will serve you very well in life. Do the hard work now, make future you thankful for your efforts (because your future life will be much easier), and be able to show off a project that is very unique for a web development class.

# [Laravel](https://laravel.com/)
Laravel is a web development framework that simplifies the web development process in the long run. Spend less time mucking about in PHP and HTML, and more time actually making your website.
## Setting up Laravel
I'm don't plan on writing abridged walkthroughs for this page, just follow the steps [here](https://github.com/cytopia/devilbox/blob/master/docs/examples/setup-laravel.rst) and you'll be set to use Laravel.

Note: You'll need to make a new project for this to work. You can bring in your current work later, don't worry.

# Using Only the Required Docker Containers and Running the Background
To start only the docker containers we need _and_ have Docker run in the background (no need to keep the terminal open), just run `docker-compose up -d httpd php mysql` (make sure you're in your Devilbox directory). If you want to see all the debug stuff again, just remove the `-d`.

To stop Docker containers running in the background, we just need to run `docker-compose down` (again, make sure you're in your Devilbox directory).
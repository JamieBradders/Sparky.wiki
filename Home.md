# Welcome to Sparky!

Sparky is a static site generation tool that is built up of multiple Gulp tasks. The purpose of this tool is to enhance the speed of static website development. There is no GUI for Sparky and the current version of this tool is very much tailored towards developers who simply need a solution to speed up their static website development workflow.

With that said let's get to it.

## Installation

### Prerequisites

There are a few dependencies that you must have installed globally before continuing:
- Gulp
- Bower
- Node/NPM
- JSPM

Once you have installed all of the global dependencies and cloned the repository, fire up your terminal. Navigate to your Sparky directory and simply run `npm install && jspm install`. **Note:** you may need to use `sudo` here.

To make this step easier, I will be refining this step and putting some kind of task together that will tackle this next stage, but for now please do the following.

Once your node and jspm dependencies have been installed, you will need to run `bower install` to install the UI Framework dependencies. Once you have this we can begin with the Gulp commands.

### Build Assests and Watch

Running `gulp` will compile views, articles, scripts, styles, compress images and trigger the watch command which simply watches folders within the app/ directory for any changes and kicks off the appropriate command. At the moment this does not run the live reload web server. If you use iTerm (or something similar) I would suggest opening a new tab, navigate to your project directory and then run `gulp webserver` this will trigger the web server and your browser window will open and be pointed to `localhost:3000`. Voila! Here is your site!


## Get Started

Awesome. Now we have our Gulp Dependencies, we need to install our Bower dependencies and kick start our local server. Sparky uses a Gulp module called `gulp-webserver` this package will generate a webserver that you can use as your local environment and it also includes livereload support this means you won't have to keep refreshing your browser manually following a change to your files.

## Project Structure

More to follow...

## Views

Views are built using the Pug (Previously known as Jade) templating language. Pug comes with a lot of great features that it's other counterparts offer (includes, extend etc). For more information on Pug [please read the documentation](http://jade-lang.com/).

More to follow... 
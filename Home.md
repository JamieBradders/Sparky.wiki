# Welcome to Sparky!

Sparky is a static site generation tool that is built up of multiple Gulp tasks. The purpose of this tool is to enhance the speed of static website development. There is no GUI for Sparky and the current version of this tool is very much tailored towards developers who simply need a solution to speed up their static website development workflow.

With that said let's get to it.

## Installation

### Prerequisites

There are a few dependencies that you must have installed globally before continuing:
- Gulp
- Bower
- Node/NPM
- JSPM

Once you have installed all of the global dependencies and cloned the repository, fire up your terminal. Navigate to your Sparky directory and simply run `npm install && jspm install`. **Note:** depending on your local setup you may be told that you do not have administration privileges if this is the case then simply run `sudo npm install`.

## Get Started

Awesome. Now we have our Gulp Dependencies, we need to install our Bower dependencies and kick start our local server. Sparky uses a Gulp module called `gulp-webserver` this package will generate a webserver that you can use as your local environment and it also includes livereload support this means you won't have to keep refreshing your browser manually following a change to your files.

To make things easier we have provided the required commands within the package.json. This means you can simply run `npm start` to kick start the environment for the first time. Now you have all of the required dependencies and a running webserver - nice work! **Note:** from this moment onwards you can just run the `gulp` command to compile assets and build the local server.

## Project Structure

More to follow...

## Views

Views are built using the Pug (Previously known as Jade) templating language. Pug comes with a lot of great features that it's other counterparts offer (includes, extend etc). For more information on Pug [please read the documentation](http://jade-lang.com/).

More to follow... 

## SCSS

More to follow...

## Javascript

More to follow...
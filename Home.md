# Welcome to the Sparky wiki!

This will change overtime but for new we can just use it as a way of tracking features, unless it becomes too much of a carry on then we can try Trello.

## sparky.json

The `sparky.json` file is intended to be a config file which works with the gulp file. Here we can specify directories for assets but I also want us to be able to define what components we want from the Bootstrap folder which is pulled from Bower.

For this I have found a module called gulp-bootstrap-configurator which seems to work with the latest stable release of Bootstrap. Although, when BS 4 is released we may need to consider submitting a pull request to this module if support hasn't been put together in time.

### pretty-urls

A feature that I am currently working on is to allow pretty urls. In other words, when a user creates an article it means the url will not include `.html` extension transforming `/articles/my-post.html` into `/articles/my-post/` I think this will be a handy feature as the urls are nicer.

## Future Plans

### Yeoman Generator

It would be ideal to put this onto a Yeoman Generator, where (if possible) we could ask the developer what UI Framework they wish to use, e.g. Bootstrap, Materialise or Foundation, and then the sparky.json file is constructed based on the results.
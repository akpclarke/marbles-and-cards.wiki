# Technologies Used
## Server
### Node.js (planned)
Node.js lets us to run JavaScript outside the context of a browser, which allows us to build and run our backend using JavaScript

## Client
### Phaser 3
Phaser 3 is a JavaScript game engine that allows us to manage a 2D game running in an HTML canvas element and leverage WebGL to render its graphics

### Webpack
Webpack bundles all the source code files into a single file that is served to the client. This allows us to use import statements in JavaScript files without direct references because Webpack will find any imported dependencies for us every time it builds the bundle.
   * _Webpack CLI_ (Command Line Interface) provides us with command line tools for running and managing Webpack
   * _Webpack Dev Server_ provides us with a development server that works with Webpack so that we can just save our code and refresh the web page, instead of always having to manually rebuild the bundle. We can start this server using the `npm run dev` command in a Node terminal
   * _Webpack HTML Plugin_ builds an index.html to go alongside the Webpack bundle. This file is based on a template file as defined in the Webpack config file
   * _CSS Loader_ allows Webpack to process CSS files and allows us to import CSS in our JavaScript files
   * _Mini CSS Extract Plugin_ is an alternative to Style Loader. This adds our imported CSS to the bundle, but keeps all of the styles in a separate sheet instead of injecting them into the JavaScript file
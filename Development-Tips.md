## Nodemon for re-running node.js server on file change
During development if you want to automatically restart your server when a file change is made, so you can immediately see your changes as you develop, then download Nodemon - https://github.com/remy/nodemon.

To install Nodemon, type in the following command:

`npm install -g nodemon`

This will install it globally to your computer, then to start the Node.js web server type from your web application folder:

`nodemon`

This will automatically find the app and run the server, watching for any changes in the code and immediately restarting if so.
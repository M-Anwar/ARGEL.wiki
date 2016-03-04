## Setup
Download Node Webkit from github at this link: https://github.com/nwjs/nw.js/

## Running App
1. Navigate to where you have installed node webkit 
2. Open up a terminal and type
`nw /path/to/app`
where /path/to/app is the frontApp folder on our github repo, which stores the package.json file

##First Time Running or On Dependency Update
node_modules is not included in the github repo, so if it is your first time running the app, or if you get errors about missing modules make sure you follow the next few steps to update your dependencies (requires node.js installed in path). 
 
1. Navigate to /path/to/app which is the frontApp folder in our github repo  
2. Type `npm install`
3. Run the app as mentioned in the "Running App" section.
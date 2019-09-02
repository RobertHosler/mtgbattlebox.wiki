**install node**
* apt install nodejs

**install npm**
* apt install npm

**install npm dependencies, install all dependencies listed in package.json**

* EX: npm install async

**Compile the server code, code from the /server folder will be compiled into the .compiled folder

* npm run-script compile

Compile will continue to watch for any changes to the files in the server folder and update them accordingly in their corresponding .compile versions.

**Run server using**

* npm start

**Find local server at **http://localhost:3000/

**Use ctrl+c to terminate server**

**install [grunt](https://gruntjs.com/getting-started)**

* npm install -g grunt-cli

If on windows, ensure npm from AppData/Roaming folder is on the PATH variable you will see grunt.cmd in there.

**debug server in vscode using the Debug via NPM launch configuration**

* In the menu... Debug > Start Debugging (F5)

VSCode will launch the server and attach the debugger to the code within the server folder using source maps.
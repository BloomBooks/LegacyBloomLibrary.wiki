The following is just basic web development stuff, nothing special for Bloom here.

# Server
You need some way to serve up pages to yourself as you develop. A fine option is [Mongoose](https://code.google.com/p/mongoose/downloads/list).

Pick the Mongoose-X.exe (e.g., Mongoose-4.1.exe) download option.

You will probably want to Unblock Mongoose-X.exe (Bottom of General page in Properties of the file).

Put Mongoose-X.exe in some convenient folder. In the folder, create mongoose.conf with contents like the following: (Change C:\dev to the appropriate path to your BloomLibrary root folder):

    listening_ports 5800
    document_root C:\dev\BloomLibrary\src\BloomLibrary_AngularApp/app

Execute mongoose-X.exe. You should see an icon in your system tray (a tiny greenish animal).

Open http://localhost:5800 in a browser. If all is well it should show the current version of the BloomLibrary UI, currently just a tree of links, Title/Home/Browse.

# IDEs
Use whatever you like. JetBrains has kindly granted an open source license to [WebStorm](http://www.jetbrains.com/webstorm/)for development of Bloom by the core team. Or you can use VS, Eclipse, VIM, whatever.

# Node
If you don't already use the Node Package Manager, [install it](http://nodejs.org/download/).

# Karma
We're using [karma](http://karma-runner.github.io/0.8/index.html)as a continuous background test runner (with Jasmine as the unit test framework).

npm install -g karma

(You can execute this command from a DOS prompt. -g makes it global so it doesn't matter what your current directory is. I think you need to open the DOS window AFTER installing Node Package Manager, so it will know the addition NPM makes to your path and thus be able to find the command.)

# Working with the repository

This process is very similar to the one for Bloom Desktop. See [BloomDesktop Workflow](https://github.com/BloomBooks/BloomDesktop/wiki/Workflow)
The following is just basic web development stuff, nothing special for Bloom here.

# Server
You need some way to serve up pages to yourself as you develop. A fine option is [Mongoose](https://code.google.com/p/mongoose/downloads/list)
Edit your mongoose.conf to something that makes sense for your machine, for example:

    listening_ports 5800
    document_root C:\dev\BloomLibrary\src\BloomLibrary_AngularApp/app

Open http://localhost:5800

# IDEs
Use whatever you like. JetBrains has kindly granted an open source license to [WebStorm](http://www.jetbrains.com/webstorm/)for development of Bloom by the core team. Or you can use VS, Eclipse, VIM, whatever.

# Node
If you don't already use the Node Package Manager, [install it](http://nodejs.org/download/).

# Karma
We're using [karma](http://karma-runner.github.io/0.8/index.html)as a continuous background test runner (with Jasmine as the unit test framework).

npm install -g karma
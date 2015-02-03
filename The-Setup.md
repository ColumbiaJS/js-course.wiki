[[◄ Back (Github Workflow)|Github Workflow]] `      ` [[Next (Grading) ►|Grading]]

#### Table of Contents

First, consider using [laptop](https://github.com/thoughtbot/laptop) if you haven't already - it will setup a whole bunch of this for you

1. Setup git. Refer to [Jae's excellent tutorial](http://www.cs.columbia.edu/~jae/3157/files/git-tutorial.pdf) and [the accompanying recitation](https://github.com/serenasimkus/cs3157-recitations/blob/master/recitation-3.md)
2. If you're not on Github, sign up for Github (ask for an educational account so you can get some extra repos).
3. Get [hub](https://github.com/github/hub) - the command-line wrapper for git: http://hub.github.com/
4. Install [Node.js](http://nodejs.org/) (Node.js® is a platform built on Chrome's JavaScript runtime for easily building fast, scalable network applications. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient, perfect for data-intensive real-time applications that run across distributed devices.)  Please note, you can install npm with curl using `curl -L https://npmjs.com/install.sh | sh` but you may have to setup the path and other configuration variables.  [See the README for more on this](https://github.com/npm/npm).
5. Make sure Node.js has been installed by running `$ node -v`
6. Make sure NPM is also installed (it now comes bundled with node) `$ npm -v`
  * You can now run the Node REPL (read-eval-print loop) by running `$ node`
  * If you are having issues with running npm and need to run `sudo` every time, as per [issue #5](https://github.com/ColumbiaJS/js-course/issues/5), running `$ sudo chown -R $USER ~/.npm` should fix it. If this doesn't work, you may also have to run `$ sudo chown -R $USER /usr/local/bin`. Alternatively, you can install [nvm](https://github.com/creationix/nvm), which manages different versions of node and npm, and which should also fix this problem.
7. Install grunt globally using `$ npm install -g grunt-cli`
8. Install bower globally using `$ npm install -g bower`
9. Install yeoman `$ npm install -g yo`
10. Install some angular seed projects: `$ npm install -g generator-angular-fullstack` [AngularJS Full-Stack generator](https://github.com/DaftMonk/generator-angular-fullstack)
11. Install homebrew
12. Install mongodb with homebrew.  After installing, you may need to run `$ mkdir -p /data/db` to create the directory mongo will use for its databases.  You should then be able to run mongo using `$ sudo mongod`.
13. Make sure MongoDB is installed and you can run mongod (you will have to do this under sudo)

#### If you've gotten hub, create a new project locally and on Github with

```sh
$ mcd js // mcd is a shortcut command for mkdir [dirName] && cd [dirName]
$ hub init
$ touch README.md
$ hub add . && hub commit -m "initial commit"
$ hub create [optional_organization_name]/[repo_name] -d "[repo_description]"
$ hub push origin master
```

#### Otherwise

1. Create a directory `$ mkdir my-new-project && cd $_`
2. Run yo angular-fullstack `$ yo angular-fullstack [app-name]`
3. Create a git repo with a README
4. Create a package.json file with `$ npm init`

#### Optionally

1. use the setup to setup your mac.
2. Learn about dotfiles.
3. Learn vim.
4. Get [rcm (rc file (dotfile) management)](https://github.com/thoughtbot/rcm)


[[ https://i.cloudup.com/bDkmXyEmr5.png | height=80px | alt=Grunt]]
[[ https://cldup.com/Rg6WLgqccB.svg | height = 80px | alt=npm]]
[[ https://cldup.com/0286W-2y27.png | height = 80px | alt=karma]]
[[ https://i.cloudup.com/Ka0R3QvWRs.png | height = 80px | alt=bower]]
[[ https://raw.githubusercontent.com/gulpjs/artwork/master/gulp-2x.png | height = 80px | alt=gulp]]
[[ https://i.cloudup.com/LYSQDzsBKK.png | height = 80px | alt=less]]
[[ http://sass-lang.com/assets/img/logos/logo-b6e1ef6e.svg | height = 80px | alt=sass]]
[[ https://cldup.com/P3MQgWdDyG.png | height = 80px | alt=yo]]
[[ https://cldup.com/wpGXm1cWwB.png | height = 80px | alt=express]]
[[ https://d21ii91i3y6o6h.cloudfront.net/gallery_images/from_proof/1647/small/1405586570/browserify-2-hexagon-sticker.png | height = 80px | alt=browserify]]
[[ https://angularjs.org/img/AngularJS-large.png | height = 80px | alt=AngularJS]]
[[ http://sequelizejs.com/images/logo.png | height = 80px]]
[[ http://3.bp.blogspot.com/-FyUpmcdzVUo/U0jcggP0lEI/AAAAAAAAR3c/5c7xie7hy8c/s1600/jshint.png | height = 80px]]

http://sequelizejs.com/ [Sequelize is an easy-to-use multi sql dialect object-relationship-mapper for node.js. It currently supports MySQL, MariaDB, SQLite, PostgreSQL and MSSQL.](https://github.com/sequelize/sequelize | alt=Sequelize]]

### For Windows Users

This course on Pluralsight, which is all about Mongo and Node, is done entirely on a Windows machine, and the second section, "Setting Up the Demo Application", goes through how to set up your machine in detail:

http://www.pluralsight.com/courses/mongoose-for-nodejs-mongodb

This course about WebStorm is also for Windows (although applies to Mac as well) and details the installation process on Windows.

http://www.pluralsight.com/courses/webstorm-fundamentals

[also see Issue 1](https://github.com/ColumbiaJS/js-course/issues/1)

[[◄ Back (Github Workflow)|Github Workflow]] `      ` [[Next (Grading) ►|Grading]]

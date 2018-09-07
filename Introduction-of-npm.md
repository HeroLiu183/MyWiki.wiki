# What is npm?
  
* npm can be considered as a package service, which provides programmers(in JavaScript) to share codes to others or use the existing codes from others. 

* npm is consisted by following three components 

       1. the website: where you can search packages and register npm account.
       2. the command interface (CLI): use it to operate packages for projects and download or push packages.
       3. the registry: it stores all the packages for users to download.
# Install npm
1. Install Node.js: npm is written in Node.js, before getting start npm, you need to install Node.js first. you can download Node.js from it's [official website](https://nodejs.org/en/download/), please select LTS version which is tested by npm. You can test your installation by following commands in CLI(ex:CMD, powerShell), that will return the numbers of current Node.js and npm versions.

        node -v
        npm -v
2. To update npm with following command

        npm install npm@latest -g

# Install npm package locally 
There's two ways to install npm packages for your porject

1. Install package directly for you project: run `npm install ${package_name}` command in your project directory. after install npm will create a new folder `/node_moules`, and it will contain loadash folder shows as following

        cd C:/Lab/my_project
        npm install loadash

     ![](https://github.com/HeroLiu183/MyWiki/blob/master/IntroductionOfNpm/install_loadash.png)

2. Manage packages with package.json file: 
   * you need create `package.json` and add project name and version in two ways
      1. Just create a file then named `package.json` init it wiht project name and version.
      2. Run a CLI command, then it will help you create `package.json` file.
      
      * `npm init`

     ![](https://github.com/HeroLiu183/MyWiki/blob/master/IntroductionOfNpm/createPackageJsonFile.png) 

   * then run `npm install ${package_name} --save`, will crate `package.json` file, which record the package dependency of project. 

     ![](https://github.com/HeroLiu183/MyWiki/blob/master/IntroductionOfNpm/install_loadash.png)

   * then it will update `package.json` file.

     ![](https://github.com/HeroLiu183/MyWiki/blob/master/IntroductionOfNpm/packageUpdated.png)

   * the benefit use pagckage.json manage your package dependency is that, others can reproduce your project on their own environments by `npm install`.

more detail([npm website](https://docs.npmjs.com/getting-started/installing-npm-packages-locally))

# Reference
[npm official site](https://docs.npmjs.com/getting-started/what-is-npm)
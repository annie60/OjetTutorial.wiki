## What did I just download? 

Yes you already have the code, but in case you are wondering what is inside of it here is a quick explanation.

The code is an OJET Basic Web Application. So what you have right now is some simple code that resulted from the instruction `ojet create --template=blank` plus some modifications that will allow you to start seeing the power of Oracle Jet on some simple steps.

If you ask 

>Why blank and not a navigation template?

well in this section of the tutorial I just want you to understand the structure and how to feel comfortable with all the sections that OJET presents on a project.

Okay let's start dissecting the content!

### Project Structure

If you go to the directory of the project you will have the following
```
 - src

  - css
   - images
     favicon.ico

  - js
    - views
      home.html
    - viewModels
      home.js

    main-release-paths.json
    main.js

  index.html

 Gruntfile.js
 oraclejetconfig.json
 package-lock.json
 package.json
```
Pretty simple and clean structure for a web application. 

#### Configuration Files:

* Gruntfile.js
* oraclejetconfig.json
* package-lock.json
* package.json
* main-release-paths.json
* main.js

All of the configuration packages and files are created by default by Oracle Jet when you ask to create a new application. These files are used by the Require, Grunt and Oracle Jet features to load libraries and dependencies automatically and exactly as you need them, even if you deploy the application on a production environment, so this means there is a lot of important information on them but that doesn't mean they can't be modify. 

As a matter of fact if you need to deploy you're application on a new environment you need to make sure the packages files and configuration files are updated with the right versions of the libraries you are using and that all the libraries you are using are listed there, if you don't your application probably wouldn't run as you expect it or even worse it won't build at all.

You should go ahead and open each of the files mentioned before and understand what is it doing. 

## Code sections

Note the `views` and `viewModels` directories there, those will be our main priority when we start coding. As you probably know, Oracle Jet uses the MVVM (Model View View Model) Pattern

![](https://www.objc.io/images/issue-13/mvvm1-16d81619.png)

So those directories will be our main priority. Views being the HTML files that will contain all of our structure of elements to show and ViewModels being the JAVASCRIPT files that will act as the controller of each given view, with all the logic to interact with the actions triggered from the view.

## First run is the most important

Okay now that we have a basic knowledge of what do we have, it's time to build and run it.

1. On a terminal go to the directory in which the project is and enter `ojet build`
2. Now go ahead and enter on the terminal `ojet serve`.
3. You are done!

If it all went well you should had seen that after the build finished successfully, the web directory should had been created. As you enter the second instruction it should had open the browser with a blank page.

In case you had any error while building, please make sure that you have download the 4.0 version of Oracle Jet plus the tooling.

`npm install @oracle/oraclejet`

`npm install @oracle/oraclejet-tooling`

and this should be on the `node_modules` directory as well.

[Further troubleshoot](http://docs.oracle.com/middleware/jet400/jet/developer/GUID-9CC17D6D-CEC2-4815-B19B-597E4D370BD9.htm#JETDG213)

[Discover how to change the structure of the project and all the configuration files](http://docs.oracle.com/middleware/jet400/jet/developer/GUID-ACB7BD4E-BAAC-4A9E-B52A-6B2933CD222C.htm#JETDG-GUID-079D873B-5B18-4997-BD82-1B7E7095C382)
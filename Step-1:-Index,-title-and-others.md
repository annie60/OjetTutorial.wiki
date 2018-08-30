## Index model and view
Let's go ahead and open the `index.html` page

Simple html code right? As you can see there is a line
``` HTML
<!-- injector:theme -->
```

and there is another
``` HTML
<!-- endinjector -->
```

forgot to erase the comments? 

Sadly no

This little lines are **REALLY** important for the Grunt script to create a correct compilation of the CSS files that your theme is going to use and the style of the application in general. So no, don't erase them for now.

Wait ... where is the index view model? It doesn't have one?

Well it actually doesn't so let's start there:

### Steps

1. Create a new file called `appController.js` on the `src/js/` directory
2. Start defining the required scripts, on RequireJS nomenclature, for the controller.
``` javascript

define(['ojs/ojcore','knockout','ojs/ojknockout'],
...
```
This three required scripts are the basic ones needed on the model. 

As you can see here we used `define` instead of `require` and this is because the require definition is already been made. In a few steps we will see where and how does it defines where to get all these scripts.

3. Start a function as the second parameter on the `define`, that receives as arguments the libraries previously said.
```javascript

define(['ojs/ojcore','knockout','ojs/ojknockout'],
function(oj,ko){

}
```

4. Now let's create a constructor function inside of the one we just made.
``` Javascript

define(['ojs/ojcore','knockout','ojs/ojknockout'],
function(oj,ko){
  function ControllerViewModel(){
    var self = this; //This declaration helps identify the model properties without mixing DOM properties.
  }
  return new ControllerViewModel();
}
```
As you see here we are creating a model and returning it as part of this define. This will be loaded as bindings for the view.

5. Create an observable variable as a property of the model, this variable will contain the name of the application.
``` Javascript

define(['ojs/ojcore','knockout','ojs/ojknockout'],
function(oj,ko){
  function ControllerViewModel(){
    var self = this; //This declaration helps identify the model properties without mixing DOM properties.
    
    // Header
    // Application Name used in Branding Area
    self.appName = ko.observable("BasicApp");
  }
  return new ControllerViewModel();
}
```
That's it for the index model for now. Let's see how all the binding and initial require are loaded.

## Main file and require script

As mentioned before the initial require is been made on another file and that is the `main.js` file, so let's go ahead open that also.

This file has already content on it, all of it is part of the require configuration function. 
``` javascript
requirejs.config(
  {
    baseUrl: 'js',

    // Path mappings for the logical module names
    // Update the main-release-paths.json for release mode when updating the mappings
    paths:
    //injector:mainReleasePaths
    {
      'knockout': 'libs/knockout/knockout-3.4.0.debug',
      'jquery': 'libs/jquery/jquery-3.1.1',
      'jqueryui-amd': 'libs/jquery/jqueryui-amd-1.12.0',
      'promise': 'libs/es6-promise/es6-promise',
      'hammerjs': 'libs/hammer/hammer-2.0.8',
      'ojdnd': 'libs/dnd-polyfill/dnd-polyfill-1.0.0',
      'ojs': 'libs/oj/v4.0.0/debug',
      'ojL10n': 'libs/oj/v4.0.0/ojL10n',
      'ojtranslations': 'libs/oj/v4.0.0/resources',
      'text': 'libs/require/text',
      'signals': 'libs/js-signals/signals',
      'customElements': 'libs/webcomponents/custom-elements.min',
      'proj4': 'libs/proj4js/dist/proj4-src',
      'css': 'libs/require-css/css'
    }
    //endinjector
    ,

    // Shim configurations for modules that do not expose AMD
    shim:
    {
      'jquery':
      {
        exports: ['jQuery', '$']
      }
    }
  }
);
```
If you see the first part is the definition of the base directory to use (`js`) and the paths of the basic libraries needed on an Oracle Jet app.
``` javascript
baseUrl: 'js',

    // Path mappings for the logical module names
    // Update the main-release-paths.json for release mode when updating the mappings
    paths:
    //injector:mainReleasePaths
    {
      'knockout': 'libs/knockout/knockout-3.4.0.debug',
      'jquery': 'libs/jquery/jquery-3.1.1',
      'jqueryui-amd': 'libs/jquery/jqueryui-amd-1.12.0',
      'promise': 'libs/es6-promise/es6-promise',
      'hammerjs': 'libs/hammer/hammer-2.0.8',
      'ojdnd': 'libs/dnd-polyfill/dnd-polyfill-1.0.0',
      'ojs': 'libs/oj/v4.0.0/debug',
      'ojL10n': 'libs/oj/v4.0.0/ojL10n',
      'ojtranslations': 'libs/oj/v4.0.0/resources',
      'text': 'libs/require/text',
      'signals': 'libs/js-signals/signals',
      'customElements': 'libs/webcomponents/custom-elements.min',
      'proj4': 'libs/proj4js/dist/proj4-src',
      'css': 'libs/require-css/css'
    }
    //endinjector
    ,
```
All of this is also surrounded with an injector, in this case the file is a `.json` that contains the release paths for the libraries when it is deploy. Those injectors are important as well since the Grunt script is going to look for it when you try to build and deploy the application.

Later on there is a small section to get the JQuery libraries.
``` javascript 
// Shim configurations for modules that do not expose AMD
    shim:
    {
      'jquery':
      {
        exports: ['jQuery', '$']
      }
    }
```

That's it for the require configuration and now we see the main `require` definition at the end of the file.

``` javascript
require(['ojs/ojcore', 'knockout', 'jquery', 'ojs/ojknockout'],
  function (oj, ko, $) {
    $(function () {
      function init() {
      }

      // If running in a hybrid (e.g. Cordova) environment, we need to wait for the deviceready
      // event before executing any code that might interact with Cordova APIs or plugins.
      if ($(document.body).hasClass('oj-hybrid')) {
        document.addEventListener('deviceready', init);
      } else {
        init();
      }
    });
  }
);
```
This is where the magic of the bindings is going to happen and, as mentioned before, is where the main require definition is been made.

You can think of it as the initializer of the whole application. This is mainly because the approach of the Jet applications to design one page application, you can read more about this on the OJet documentation.

Let's start with some changes.

### Steps
1. Go to the `index.html` file and add a DIV element inside of the body tag and add the attribute id equals to `globalBody` and save
2. Inside the new Div element add a `h1` element and put a text binding to the variable `appName`
3. Go back to the `main.js` file and look up for the JQuery function inside the require definition and erase everything inside of it.
``` javascript
require(['ojs/ojcore', 'knockout', 'jquery', 'ojs/ojknockout'],
  function (oj, ko, $) {
    $(function () {
      
    });
  }
);
```
As a side note, you will usually need to have both the view and the view model at the same time so you can have better understanding of what you are doing.

4. Add a new required script to the require array and into the function, this new script will be the `appController.js` file.
``` javascript
require(['ojs/ojcore', 'knockout', 'jquery','appController', 'ojs/ojknockout'],
  function (oj, ko, $, app) {
    $(function () {
      
    });
  }
);
```
Notice the order in the array is important so you can receive the expected parameter on the right position in the function arguments.

5. Add the function to apply bindings to the index new element, inside of the jquery function.
``` javascript
$(function () {

ko.applyBindings(app, document.getElementById('globalBody'));

});
```

6. Build and run your application

You should be able to see the heading with the name you put on the view model.

7. As an additional step let's add a new view and viewModel called `home`. In preparation for the next step.

Now you are ready to go to step 2.
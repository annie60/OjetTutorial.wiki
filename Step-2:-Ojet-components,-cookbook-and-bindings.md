In the last step we made some changes to the initial version of the template and ended with an application that shows a title on the initial page, said title was been extracted from the model as a Knockout binding.

## Bindings

As you can probably guess, all the models and their respective views are associated and communicate through bindings. This is why is really important for you to understand all the properties of the knockout bindings.
The following are the most used:
- text
- value
- visible
- enable

## Ojet components

So far we haven't add a specific Oracle Jet component, just simple html elements on the views. 

To add these components we need to start talking about the [Oracle Jet Cookbook](http://www.oracle.com/webfolder/technetwork/jet/jetCookbook.html). This page will give the code needed to add a new component to your application, for example adding tables, lists or graphs.

Most of the components need the knockout binding to get or set information, but the difference is that it is integrated as a parameter on the component.

## Instructions
### A. Creating a graph on a view
If you remember on the last step we created a view and view model called `home` , let's go ahead and open both of those files.

1. Go to the cookbook and search for the basic bubble chart
2. Copy the html code that is inside of the body tag into the `home.html` file, below the `span` that is currently in there.
3. The javascript code is a bit tricky, you won't be needing the apply bindings section and neither the whole require section. You basically will need to copy the bit inside the `ChartModel` function into the `homeContentViewModel` function inside the `home.js` file
4. Change the `this` values to `self` in the javascript code you just pasted
5. You will need to add the library for the chart `ojs/ojchart` in the array of the define libraries at the `home.js` file, plus you will need to open the `main.js` file and add the `ojs/ojmodule` library in the require definition.
```javascript
define(['ojs/ojcore', 'knockout','ojs/ojchart'
], function (oj, ko) {
    /**
     * The view model for the main content view template
     */
    function homeContentViewModel() {
        var self = this;
        self.myMessage=ko.observable('Hello world');
        /* chart data */
        var bubbleSeries = [{name : "Series 1", items : [{x:15, y:25, z:5}, {x:25, y:30, z:12}, {x:25, y:45, z:12}]},
                            {name : "Series 2", items : [{x:15, y:15, z:8}, {x:20, y:35, z:14}, {x:40, y:55, z:35}]},
                            {name : "Series 3", items : [{x:10, y:10, z:8}, {x:18, y:55, z:10}, {x:40, y:50, z:18}]},
                            {name : "Series 4", items : [{x: 8, y:20, z:6}, {x:11, y:30, z: 8}, {x:30, y:40, z:15}]}];
    
        var bubbleGroups = ["Group A", "Group B", "Group C"];
  
        
        self.bubbleSeriesValue = ko.observableArray(bubbleSeries);
        self.bubbleGroupsValue = ko.observableArray(bubbleGroups);
    }
    
    return homeContentViewModel;
});
```
This last step is needed for the libraries required for the components load exactly at the time the are needed, not after or before.

As of now the view is ready and bind, but if you go ahead and run it this new part won't show anywhere. This is because we are still not calling this model to be visible in any section of our **one page** application.

So what do we do? You guess it, we bind it
### B. Showing that view in the application

The binding needed for the view to appear somewhere can be done several ways, for now we will use one of the most important components of OJET the `Module`, which will be later on used for the navigation functionality.

But first, why didn't we just add the code into the index page? Simple, the application even though is design to be a single page application doesn't mean that all the code needs to be on one file only, it actually means that even if you have N number of pages everything will end up rendering in one single page showing everything that needs to be loaded at that time and nothing more. 

Ideally this approach is taken to let the models be in charge of their view and nothing more, making it easier to understand when you are seeing the code.


1. Go to the cookbook and look up `ojmodule`. As mentioned before it will all be part of a navigation, for now just go to the HTML page of the simple example.
2. Get the code of the div element that has the `data-bind` attribute with the value of `ojModule`
3. Open the `index.html` file and paste the code inside the `globalBody` element.
4. Change the value of the attribute in the `ojModule` to be `home`, just like that no extension needed

You should have something like this
```html
<div id="globalBody">
          <h1 data-bind="text:appName"></h1>
          <div data-bind="ojModule: home">
          </div>
</div>
```
5. Build and run the app
```
ojet build
ojet serve
```

If everything went well you should be able to see the title of the application plus the graph that we just added. Any problems that you encounter please review the code for this release.
Feel free to play around with the code to get an idea of how it works.
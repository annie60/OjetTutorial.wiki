In the previous step with ended up with a more complete application, but it still made no sense or had any integration with the user interaction.
### Goal
Let's say that the web application that we have right now needs to get a name of the user first, before even showing the graph or anything else, but after entering the name it should say `hello, <NAME>`. How can we achieve this? 

### Instructions
Let's first create an input and a variable that will have that value.
1. Go to the model of home and declare one new observable variable that is called `userName`.
2. Edit the `myMessage` variable to only say `Hello,`.
3. Go to the cookbook and search for the input text component.
4. Same as before copy the libraries required for the component into the `home` model and add the `oj-input-text` element in the html file.
5. Change the value of the input text attribute `value` to `userName`
Now we have to make the visibility of the other elements depend on the existence of the user name, this can be done with the knockout property of `visible`

6. In the html file of `home` put the span message inside the sample div and add the attribute of `visible` into that div.
```html
<oj-input-text id="text-input" value="{{userName}}"></oj-input-text>

<div id="sampleDemo" data-bind="visible:username()" >
    <span data-bind="text:myMessage + '' +userName"></span>
    <div id="componentDemoContent" style="width: 1px; min-width: 100%;">
        <div id='chart-container'>
            <oj-chart
                type="bubble"
                series="[[bubbleSeriesValue]]"
                groups="[[bubbleGroupsValue]]" 
                animation-on-display="auto"
                animation-on-data-change="auto"
                hover-behavior="dim"
                style="max-width:500px;width:100%;height:350px;">
            </oj-chart>
        </div>
    </div>
</div>
```

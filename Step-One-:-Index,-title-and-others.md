Okay so now we are going to start the fun part, of course coding.

Let's go ahead and open the `index.html` page

Simple html code right? But wait ... what is that line 
``` HTML
<!-- injector:theme -->
```

and there is another
``` HTML
<!-- endinjector -->
```

I forgot to erase the comments? 

Sadly no

This little lines are **REALLY*** important for the Grunt script to create a correct compilation of the CSS files that your theme is going to use and the style of the application in general. So no, don't erase them, they are kind of important.

Wait ... where is the index view model? It doesn't have one?

Well it actually doesn't so let's start there:

1. Create a new file called `appController.js`
 it's the `main.js` file, so let's go ahead open that also.

As a side note, you will usually need to have both the view and the view model at the same time so you can have better understanding of what you are doing.

Okay going back to the `main.js` file

As you can see the nomenclature for the names of the files is to use lower case for the first one and camel case for the rest of the name. 

****Important detail, the view needs to have the same name as the view model file.****
## Things to Note First
* Knowledge and application of HTML is key to use CSS well.
* **Everyone's approach to styling is different in CSS**. No two developers style the same way.
* CSS is for design and layout mostly

* We will focus on **CSS syntax** here instead of style. We wont focus on Flexbox, animations, transitions and other pseudo elements; Just the essentials of CSS.

# What is CSS?
## Cascading Stylesheets

* Not a programming language also but a stylesheet/styling language. 
* Used alongside HTML. Can be used with other mark-up languages such as XHTML, SVG, etc.
* Used purposely for website layout and design. No logic here. However, there are some extensions such as Sass/Less, which allow the use of Variables and other functionalities in CSS (For advanced programming)

## 3 Main Methods for Adding CSS

### Inline
Directly in the HTML element (not professional). **This is not advised!**

### Internal CSS
Using <Style>tags within a single document. 
![Internal CSS example](http://i65.tinypic.com/14m9752.png)

### External CSS
Linking an external .CSS file. See example below.


## CSS Selectors
![CSS Selectors](http://i63.tinypic.com/2duckcp.png)

### Constructing a Style rule
* Each style rule in a style sheet has two main parts: _the selector_, (which determines which elements are affected) and _the declaration_, (which is made up of one or more properties/value pairs, which specifies just what should be done.)
* Declarations begin and close with _curly braces (brackets)_

### Colors in CSS

* Color names can be used (`color: red`, blue, etc)
* HTML5 color names can be used (`background:coral`)
* Hexadecimal form (`color: #00ff00;`). `00000`=black; `ffffff`=white for example; Shortcuts can also be used such as:` #ff3344` can be replaced with `#f34`
* RGB (`color:rgb(0,0,255);`)

![Sample](http://i64.tinypic.com/2cxtfv8.gif)


# Step 1 - Create the .HTML file (this is the second HTML file just for the CSS illustration)

## Expected Outcome
![CSS-output-1](http://i66.tinypic.com/nevokg.png)
![CSS output-2](http://i66.tinypic.com/55h3qf.png)
![CSS output-3](http://i67.tinypic.com/w99myo.png)

See File 1: **specialrecapclass2.html**


# Step 2 - Link .CSS file in HEAD of HTML file in the Editor
## Expected Outcome
![CSS Link in HEAD of HTML file](http://i65.tinypic.com/20872vm.png)

See File 2: **specialrecapclass2.css**
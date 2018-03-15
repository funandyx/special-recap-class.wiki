## Things to Note First
* Knowledge and application of HTML is key to use CSS well.
* **Everyone's approach to styling is different in CSS**. No two developers style the same way.
* CSS is for design and layout mostly

* We will focus on **CSS syntax** here instead of style. We wont focus on Flexbox, animations, transitions and other pseudo elements; Just the essentials of CSS.
*{ property/value} applies to all. More of reset to default.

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
* Hexadecimal form (`color: #00ff00;`). `00000`=black; `ffffff`=white for example; Shortcuts can also be used such as:` #ff3344` can be replaced with `#f34`where there are 3 pairs of repeating digits in hexadecimals.
* RGB (`color:rgb(0,0,255);`)

![Sample](http://i64.tinypic.com/2cxtfv8.gif)

### Fonts and Font-Family
* Web safe list commonly used such as: `font-family: Arial, Helvetica, Sans-Serif;`
* `font-size:16px;`. px=pixels
* `font-weight:normal;`
* In place of all the above, you can also use: `font: normal 16px Arial, Helvetica, Sans-Serif;`

### Line Height
* `line-height:1.6em` (This is usually used). You can also use `line-height:3px` to get the same outcome but not advised!


### Wrapping in <Div>
* In our example, we wrapped `<body>` (head `<h1>` & paragraph `<p>`) in `<div class="box-1"`

### Class vs id in the HTML file

* class and id are not exceptionally different when it comes to the browser enforcement. But, id can be considered as unique (e.g. .main-nav bar) while class is not unique, like it may be re-used elsewhere (e.g., "box-1"). In frameworks like Bootstrap, no ids are used for anything, ONLY classes. 

### Targeting a class
* Starts with a dot (e.g.,: `.box-1`)

* In our example, we set the width at 960px and the margin at 0. This does not enable push-ins in the browser (i.e, the text will not adjust with the browser). We created a .container in css with a corresponding <div class="container" and applied that to the selected text or area. For example, if we wrapped the width in the container class in css to 960px wide and set margins to auto, it would give it an even amount of spacing around the element. However, it does not still allow for adjustments, so we set the width to a % instead (e.g. `.container{ width:80%; margin:auto;}`

![Div Class](http://i67.tinypic.com/wjx3ma.png)

### Margins and Padding
![Box Model](http://i65.tinypic.com/fee0d2.png)

Content block
* padding is the space inside and margin is the space outside. Written as for example` p{ margin:5px 10px 5px 10px;}` This is same as `margin-top:5px;` `margin-right:10px;` `margin-bottom:5px;` and `margin-left:10px;`
* If top and bottom are same and right and left also same, we can use a shortcut:`p{ margin: 5px 10px;`
* Padding follows similar order.

## Adding Borders
* border align right;left;bottom, top
* border width, etc.

### Targeted Text Formatting
* e.g. `.box-1 h1{ font-family:Tahoma;` `font-weight:800;` `font-style:italic;` `text-decoration:underline;` `text-transform:uppercase;` `letter-spacing: 0.2em;` `word-spacing: 1em;` etc.

### Links in CSS
* Links can be applied globally for example: 
`a{`
	`text-decoration: none;`
	`color:#000;`
`}`

* a:hover{} changes hover effect.
* a:active{} for effect when active
* a:visited{} for links visited, etc

## Alignment and Floating


## Positioning in CSS



# Step 1 - Create the .HTML file (this is the second HTML file just for the CSS illustration)

## Expected Outcome
![CSS-output-1](http://i66.tinypic.com/nevokg.png)
![CSS output-2](http://i66.tinypic.com/55h3qf.png)
![CSS output-3](http://i67.tinypic.com/w99myo.png)

### See File 1: **specialrecapclass2.html**


### Step 2 - Link .CSS file in HEAD of HTML file in the Editor
## Expected Outcome![CSS Link in HEAD of HTML file](http://i65.tinypic.com/20872vm.png)

### See File 2: **specialrecapclass2.css**
# Welcome to the special-recap-class wiki!

To begin with, HTML without CSS can be very ugly. We are not focusing on style but rather #Syntax.
This first part focuses on HTML5 only.
Its important to be patient when learning syntax. Let's start:

## What is HTML
* HyperText Markup Language
* NOT a programming language. No logic or conditional statements, etc., or dynamic functionalities
* Its a markup language for  creating webpages/documents, but purely presentational.
* It is the Building block of the Web

## What we need to start

* A web browser: For this session, we will use Google Chrome
* A Text Editor: This instruction is in **Sublime Text**. You may use Visual Studio Code

## Creating an HTML file

* No server needed. All local.
* Files must end with the **.html** extension
* Will run in the web browser (Google Chrome)
* **_specialrecapclass.html_** (usually index) is the root home page

## Tag Syntax
`<tagname>content</tagname>`
`<h1>About US</h1>`
`<p>This is a paragraph</p>`

`<br/> (self closing)`
`<br>(fine in HTML5)`



### To Note:
* Element names are surrounded by **angle brackets**
* Normally come in pairs (start tag and end tag)
* End tag is usually same but with a **forward slash**
* _Some tags close themselves (XHTML)_
* `<!--` is used to insert comments. Not parsed by browser. ONLY developer sees this.

## HTML Page Structure
![HTML Structure](http://oi68.tinypic.com/nd7a6o.jpg)


`<!DOCTYPE html>`
* _**declaration. Should be first thing on the webpage.**_
This is usually followed by <html>
<head>

## Terms to know:

* Declaration `<!DOCTYPE html>`
* opening HTML tag `<html>`
* Head tag `<head>`
* Title tag `<title>` child under Head tag `<head>`
* Closing head tag `</head>`

**Body**
* heading One 
* heading two
* heading three
* heading four
* heading five
* heading six

**closing body tag**
**Closing HTML tag**

## Paragraph
* dummy text begins when you type **lorem**


# Inline vs Block Level elements

## Inline elements
* Do not start on a new line
* Take only the necessary width
`<span>, <img>, <a>`
`<strong>` makes **bold** inline
`<em> `is for emphasize (italics)
## Block elements
* start on a new line
* take full width available
`<div>, <h1> - <h6>, <p>, <form>`
`<a>` wrap link (`href=""` --> points to link and can be internal (e.g. "about.html") or external (e.g. "http://www.google.com"). 

* You can direct to open the link in a new tab by adding `target="blank"`. It now reads like this all inline: `<a href="http://google.com" target="_blank">content<a/>`

## Tag Attributes

* All tags can have attributes
* Tags provide information about an element
* Are placed within the start tag
* Make for key/value pairs (id="someid")
* Values are always in parenthesis (quote)
`<tagname`
`attribtename="attributevalue">content</tagname>`

## Lists
* Adds default padding

### Unordered Lists `<ul>`
* begins with `<ul>` tag and closes with closing tag
* child is formatted and begins with `<li>` tags
* **Unordered lists are used for Menus usually and styled**

### Ordered Lists `<ol>`
* begins with `<ol>` tag and closes with closing tag
* child is formatted and begins with `<li>` tags

## Table (for tabular data ONLY)
* begins with `<table></table>` tags
* child `<thead>` is table head
* table row `<td></tr>` child of `<thead>`
* child `<tbody>` is table body
* Use `<td></td>` for entering table data inside `<tbody>` but beginning with `<tr></tr>` tags

## Forms (ONLY creates look of form, cannot add functionality in HTML)
* PHP required to make form dynamic
* `<form action="process.php">` directs to PHP; `method="POST"` makes a post request to the Server (e.g. to add data to a database, etc)

* `<form action="process.php" method="POST"></form>`
* `method="GET"`, you can see data in URL (more advanced server-side programming)

* **label tag** `<label></label>` is used to label the `<input type="text" name="">`. The name attribute has to do with server-side programming. If submitting to PHP file, name value is how to grab attribute of this form that is submitted.(more advanced server-side programming)
`<hr>` tag is **horizontal rule** puts a line in the page just to separate things.
* labels have to be wrapped in `<div>` tags. `<div>` are block-level elements to put them on the next line. line break `<br>` separates.

e.g. 
* `<div> <label>Last Name</label>`
* `<input type="text" name="lastName">`
* `</div>`

* `<div><label>Email</label>`
* `<input type="email" name="email"></div>`
   
* `<div><textarea>` tag is used when using messages. E.g.,
* `<label>Message</label>`
* `<textarea name="message"></textarea></div>`
   
### Placeholder
* used to grey out form entry spots
E.g.
* `<div> <label>Last Name</label>`
* `<input type="text" name="lastName" placeholder="Enter last name">`
* `</div>`

### Select List
* `<div> <label>Gender</label>`
* `<select name="gender">`
* `<option value="male">Male</option>`
* `<option value="female">Female</option>`
* `<option value="other">Other</option>`
* `</div>`

* `<div><label><Age:>Email</label>`
* `<input type="number" name="age" value="30"></div>`

* `<div><label><Birthday:>Email</label>`
* `<input type="date" name="birthday"></div>`

### Input Button (Submit, etc.)
* `<input type="submit" name="submit" value="Submit"></div>`

### Button Tag
* JavaScript needed to work correctly
* `<button>Click Me</button>`

### Images Tag
* <img> is a self-closing tag
* `<img src="images/pic.jpg">` -----**images** points to the directory or source file of the image
* Image file has to be in the same folder or directory
* `<img src="images/pic.jpg" alt="My Pic" width="200">`. The text displays when the images for some reason does not render or load.

Alternatively, the image can also be wrapped up. Browsers do not only open web links, they open other files once pointed to. This can be done using:
* `<a href="images/pic.jpg">`
* `<img src="images/pic.jpg" alt="My Pic" width="200"></a>`


### Quotations
**Block Quote**
*`<blockquote>` takes an attribute called `<cite>`


**Abbreviate**
* `<abbr title="World Wide Web">WWW</abbr>` in `<p></p>`

* <p><cite>HTML special Recap Class</cite> by Andrew and Sunday</p>


# Step 1 - Create the .HTML file
## Expected Outcome
![Output-1](http://i68.tinypic.com/nlsk8w.png)
![Ouput-2](http://i64.tinypic.com/10nx99e.png)
![Output-3](http://i66.tinypic.com/mtqpkw.png)

See File 1: **specialrecapclass.html**


# Step 2 - Link Blog to Website
## Expected Outcome

![Blog-output](http://i64.tinypic.com/5b71pc.png)

## HTML5 Semantic Tags
A semantic element clearly describes its meaning to both the browser and the developer.
`* <header></header>`
`* <footer></footer>`
`* <aside></aside>`
`* <article></article>`
`* <nav></nav>`
`* <section></section>`
`* <details></details>`

![HTML5 Semantic Tags](http://i68.tinypic.com/jzu1c6.jpg)
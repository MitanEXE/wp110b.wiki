# HTML
All HTML Document must start with declaration : `<!DOCTYPE html>`  
This declaration only appear once, and it appear at the top page HTML.

## Tags
Tag HTML is one of the basic to master this MarkUp Language. Every Tags have different result, as you can see this below are some of Tags that often being used.

| Tag | Function |
| --- | --- |
| `<!– ….–>` | Used to give a comment or description |
| `<!DOCTYPE html>` | Used to Define document type |
| `<a>` | Defines an anchor, used to reinforce each other between one HTML document to another HTML document |
| `<b>` | Make text bold |
| `<p>` | Make paragraphs |
| `<h1>` | Make heading one |
| `<body>` | Define body/content of html document |
| `<head>` | Define header section of html document |
| `<title>` | Define page title |
| `<div>` | Define page |
| `<link>` | Define relationships between documents |
| `<script>` | Defines a client-side script |
| `<table>` | Define table |
| `<th>` | Defines header cells in a table |
| `<td>` | Defines cells in a table |
| `<tr>` | Creating rows in a table |
| `<ul>` | Defines a list in bullet format |
| `<li>` | Define list |

## Attribute
Attributes are additional information used in the opening tag. this information can be in the form of instructions for applying color effects, thickness, etc. Attribute usually has 2 parts, namely name and value, can be written **name="value"**. writing the value is enclosed in two quotation marks (can be used in single or double quotes). The following is an example of writing attributes in HTML:
```
<html>
<head>
  <title></title>
</head>
<body>
  <h2 align="center">Attribute on HTML</h2>
</body>
</html>
```
***

# CSS
CSS stands for cascading style sheets, which is the language used to determine the appearance and format of web pages. With CSS, you can set the font type, text color, and page background.
CSS is used in conjunction with markup languages, such as HTML and XML to build an attractive and functional website that works.
CSS have two types, there are Linking External CSS and Internal CSS and these below is the examples.
1. Internal CSS
```
<h2 style="color: white; text-align: center">Hello world</h2>
```
2. External CSS
External CSS mean that the styling is separated and not in the same page. When you try to using External CSS, you need to link the CSS File to the Page.
```
<link rel="stylesheet" type="text/css" href="style.css">
```
For example, the file name `style.css` then you link it with link tag and you just simply make the style like this below.
```
body{
    background: #35A9DB;
    font-family: roboto;
    text-align: center;
}
 
h1{
     color: #fff;
}
```
## Result from CSS
`index.html`
```
<!DOCTYPE html>
<html>
<head>
	<title>Hello World</title>
	<link rel="stylesheet" type="text/css" href="style.css">
</head>
<body>
	<h1>Hello World</h1>
 
	<div class="center">
		<div class="box box1">box 1</div>
		<div class="box box2">box 2</div>
		<div class="box box3">box 3</div>
		<div class="box box4">box 4</div>
		<div class="box box5">box 5</div>
		<div class="box box6">box 6</div>
		<div class="box box7">box 7</div>
		<div class="box box8">box 8</div>
	</div>
</body>
</html>
```
`style.css`
```
body{
	background: #35A9DB;
	font-family: roboto;
	text-align: center;
}

h1{
	color: #fff;
}

.center{
	margin: 10px auto;
	width: 1150px;
}

.box{
	background: #fcfcfc;
	padding: 20px;
	width: 200px;
	float: left;
	margin: 20px;
	height: 200px;
}

.box1{
	border-radius: 10px 10px 10px 10px;
}


.box2{
	border-radius: 40px 20px 60px 90px;
}

.box3{
	border-radius: 2px 140px 20px 60px;
}

.box3{
	border-radius: 20px 10px 80px 10px;
}

.box4{
	border-radius: 0px 50px 0px 50px;
}

.box5{
	border-radius: 0px 0px 0px 0px;
}

.box6{
	border-radius: 100%;
}

.box7{
	border-radius: 40px 10px;
}

.box8{
	border-radius: 10px 10px 50% 50%;
}
```
![image](https://user-images.githubusercontent.com/59639861/174131876-d309da3d-0d42-4298-90ed-890281baad3d.png)
***
# JavaScript
Some people say, learning Javascript is difficult, because when you see the results in a web browser, the error message does not appear. This opinion is not true. Because we can see it through the console. 
## Basics
```
console.log("Hello World!");
```
We can open the Javascript console via Inspect **Element->Console**, the following below is the result from the console

`Hello World!`
Also, we can add new variables and logical operations when using JavaScript.
```
const y = 1;
console.log(y+1); // Print out "2"
```
```
if('condition') {
        // If, and Else
        }

switch('condition'){
       // Switch Case
        }

condition ? 'trueCondition':'falseCondition' // Ternary Operation
```
## Inline & External Code
JavaScript also can be wrote on inline code, for example:
```
<a href="#" onclick="alert('Yey!')">Click Me!</a>
```
JavaScript also can be wrote on External, the concept like External CSS. It's a little bit different, because we need tag `script`. 
```
<script src="test.js"></script> // Local
<script src="https://www.github.com"></script> // From URL
```
## Arrays
| Code | Function |
| --- | --- |
| `array.push(5)` | put "5" into the array as the last element |
| `array.pop()` | pop the last element out from array |
| `array.shift()` | delete the first element of an array |
| `array.join('a')` | use "a" character to link the array, ex[1,2,3] >> a1a2a3 |
## Function
A JavaScript function is defined with the function keyword, followed by a name, followed by parentheses ().
Function names can contain letters, digits, underscores, and dollar signs (same rules as variables).
```
function name(parameter1, parameter2, parameter3) {
  // code to be executed
}
```
There is also Function Return, which is returning the result. The code below is example of Function Return.
```
let x = myFunction(4, 3);   // Function is called, return value will end up in x

function myFunction(a, b) {
  return a * b;             // Function returns the product of a and b
}
```
The result in x will be: `12`
# ReadMe
This following link will direct to ReadMe, you will see the original source and references.
[Click Me!](https://github.com/MitanEXE/wp110b/wiki/ReadMe)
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
Attributes are additional information used in the opening tag. this information can be in the form of instructions for applying color effects, thickness, etc. Attribute usually has 2 parts, namely name and value, can be written `name="value"`. writing the value is enclosed in two quotation marks (can be used in single or double quotes). The following is an example of writing attributes in HTML:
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
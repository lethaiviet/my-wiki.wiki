# HTML Fundamentals

<table>
<tr>
    <td> No</td>
    <td> Descriptions</td>
    <td> Examples</td>
</tr>

<tr>
    <td> 01</td>
    <td> 
        <li>HTML &lt;!DOCTYPE&gt; declaration must be added on the top of <b>.html</b> files.</li>
        <li>It's NOT a tag.</li>
        <li>It's an instruction to talk with our browser about the version of HTML page is written in.</li>
    </td>
    <td>

```html
<!DOCTYPE html>
```
</td>
</tr>

<tr>
    <td> 02</td>
    <td> 
        <li><b>&lt;html&gt;</b> tag represents the root of HTML doc.</li>
        <li>It contains all, except for &lt;!DOCTYPE&gt;.</li>
    </td>
    <td>

```html
<html>
<!--the content page is written here.-->
</html>
```
</td>
</tr>

<tr>
    <td> 03</td>
    <td> 
        <li><b>&lt;head&gt;</b> element contains all the head elements.</li>
        <li>It includes style, script, document, meta info, ect.</li>
    </td>
    <td>

```html
<head>
<title>The Title of Page</title>
</head>
```
</td>
</tr>

<tr>
    <td> 04</td>
    <td> 
        <li><b>&lt;body&gt;</b> element contains all the content of page.</li>
    </td>
    <td>

```html
<body>
//the body's page is defined here
</body>
```
</td>
</tr>

<tr>
    <td> 05</td>
    <td> 
        <li><b>&lt;h1&gt; to &lt;h6&gt;</b></li>
    </td>
    <td>
<li>Input:

```html
<h1>This is heading 1</h1>
<h2>This is heading 2</h2>
<h3>This is heading 3</h3>
<h4>This is heading 4</h4>
<h5>This is heading 5</h5>
<h6>This is heading 6</h6>
```
</li>

<li>Output:
<h1>This is heading 1</h1>
<h2>This is heading 2</h2>
<h3>This is heading 3</h3>
<h4>This is heading 4</h4>
<h5>This is heading 5</h5>
<h6>This is heading 6</h6>
</li>
</td>
</tr>

<tr>
    <td> 06</td>
    <td> 
        <li><b>&lt;p&gt;</b> tag defines a paragraph.</li>
    </td>
    <td>

```html
<p>This is some text in a paragraph.</p>
```
</td>
</tr>

<tr>
    <td> 07</td>
    <td> 
        <li><b>&lt;br&gt;</b> and <b>&lt;hr&gt;</b> tags define a breakline and a horizontal line.</li>
    </td>
    <td>

<li>Input:

```html
<p>I want a breakline here. <br> And here is a horizontal line.<hr> </p>
```
</li>

<li>Output:
    <p>I want a breakline here. <br> And here is a horizontal line.<hr> </p>
</li>
</td>
</tr>


<tr>
    <td> 08</td>
    <td> 
        Some tags related to basic text formating.
    </td>
    <td>
        <li><b>&lt;i&gt;</b> tag makes the enclosed content displayed <i>italic</i>.</li>
        <li><b>&lt;em&gt;</b> tag makes the enclosed content displayed <em>emphasized </em>.</li>
        <li><b>&lt;b&gt;</b> tag makes the enclosed content displayed <b>bold</b>.</li>
        <li><b>&lt;strong&gt;</b> tag makes the enclosed content displayed <strong>strong</strong>.</li>
        <li><b>&lt;mark&gt;</b> tag makes the enclosed content displayed <mark>marked</mark>.</li>
        <li><b>&lt;u&gt;</b> tag makes the enclosed content displayed <u>underlined</u>.</li>
</td>
</tr>

<tr>
    <td> 09</td>
    <td> 
        <li><b>&lt;a&gt;</b> tags define a hyperline.</li>
    </td>
    <td>

<li>Input:

```html
<p>This is a hyperlink. Click <a href="URL link">here</a>.</p>
```
</li>

<li>Output:
    <p>This is a hyperlink. Click <a href="URL link">here</a>.</p>
</li>
</td>
</tr>
</table>
Welcome to the JRazor wiki!
JRazor is a template engine help you to render dynamic web content.

# Feature
## java grammar
writing a JRazor template is the same as writing java class!
## complied code
the template would automatic be compiled to a class 

## helpers
 lots of helpers for you to render some kind of html.<br>
such as
* HtmlHelper help you render html emlements
* UrlHelper help you generate a URI

## sections
 you can define a section 
``` java
@section header{
<header>

</header
}

```
and invoke section render in somewhere in the template
``` html
<body>
@RenderSection("header",false)
...
</body>

```
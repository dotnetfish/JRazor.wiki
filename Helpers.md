* # HtmlHelper

- ## Html.textBox  <br>

### Method
```java
HtmlString textBox(String name,String value,ElementAttributes...eleAttr);
```
### usage:
```java
@Html.textBox("name","value", new ElementAttributes("id","txtId"),new ElementAttributes("class","txt span3"))
//and you can write it in mutil line
@Html.textBox("name","value", 
              new ElementAttributes("id","txtId"),
              new ElementAttributes("class","txt span3"))
```
###result：
```html
<input type="text" name="name" value="value" id="txtId" class="txt span3" />
```
* ## UrlHelper

### Url.action

map the action to a URI
#### METHOD
```java
 HtmlString action(String action,String controller,KeyValuePair...routeData);
```
#### usage
```java
<a href="@Url.action("index","home")" >Home</a>
```
#### result
```html
<a href="/home/index" >Home</a>
```


### Url.content

render resource as link


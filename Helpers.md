* # HtmlHelper

- ## Html.TextBox  <br>

### Method
```java
HtmlString TextBox(String name,String value,ElementAttributes...eleAttr);
```
### usage:
```java
@Html.TextBox("name","value", new ElementAttributes("id","txtId"),new ElementAttributes("class","txt span3"))
//and you can write it in mutil line
@Html.TextBox("name","value", 
              new ElementAttributes("id","txtId"),
              new ElementAttributes("class","txt span3"))
```
###result：
```html
<input type="text" name="name" value="value" id="txtId" class="txt span3" />
```
* UrlHelper

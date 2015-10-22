```java html
@import java.util.Date;
@section scripts{
<script src="jquery.js" type="text/javascript"/></script>
<script type="text/javascript"/>
  $(function(){
alert("html load complete");
});
</script>
}
<html>
<head>

</head>
<body>
<font style="color:red">this is from index.jhtml</font>
@{
	String name="superstudio";
	int lineCount=10;
	Date date = new Date();
	Boolean renderIf=true;
}
<br/>
@date
<br/>
@name
<ul>
@while(lineCount>0){
	lineCount--;
	<li>@lineCount</li>
}
</ul>

@if(renderIf){
<span style="color:green;">this is in if block @name and @date </span>
}
<br/>
@Html.TextBox("txt","value",new ElementAttribute("style","color:red"))
@RenderSection("scripts",false)
</body>
</html>

```
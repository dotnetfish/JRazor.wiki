#Grammar
## Code block
  Code block  starts with @{ and ends with } or start @Keywork{ and ends with }

+ @ code block
 it looks like
```java
@{
//block code here
}
```

+ @if block
```java
@if(booleanVar){
//block code here
//...
}

```

+ @while block

```java
@while(condition){
//block code here
//...
}
```

+ @try block

AutoCloseable block only java 8 and later
```java
@try(AutoCloseable ac=new AutoCloseabeClass()){
//...
}
```

+ @for block

```java
@for(String str :strs){
//...
}
```

+ html block

```html
<text>

</text>
```

+ render variant

```java
@variant
```

+ render text in a line

```java
@:hello
```

## layout
you can define a layout frame for every template page,what you need to do just set a layout path

```java
layout="~/views/shared/_layout.jhtml";
```
## startPage
JRazor would look up every template file named “_startpage” in the  directory hierarchy 
so you can do something in _startpage template for the other pages in the directory and it's sub directory. <br>
for example, your directory hierarchy looks like this:
> views
>> home
>>> index.jhtml <br>
>>> about.jhtml <br>
>>> _startpage.jhtml //startpage2 <br>
 
>> article <br>
>>> list.jhtml <br>
>>> detail.jhtml <br>
 
>> _startpage.jhtml //startpage1 <br>

then the startpage1 would apply to every template files in views and startpage2 will only be applied to template files in home directory.


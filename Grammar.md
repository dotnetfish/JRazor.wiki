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

AutoCloseable block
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
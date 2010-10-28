## Basics
* No tabs
* "tab" == 4 spaces
* When relevant, follow mongo server rules: [[mongo server rules|http://www.mongodb.org/display/DOCS/MongoDB+kernel+code+development+rules]]
* [[eclipse formatting file|http://github.com/mongodb/mongo-java-driver/blob/master/eclipse-java-code-formatters.xml]]

## Class Structure
* public static at top
* members at bottom
* members should start with _
* members should be package private by default
* do not use this unless absolutely needed

```java
class Foo {
    static public final int CONSTANT = 5;
 
    public Foo(){
    }

    private int _member; 
}
```

## Bracing
```java
void foo(){
    if ( true ){
       print( "yay" );
    }
    else if ( true ){
       print( "boo" );
    }
    else {
       print( "zzz" );
    }
}
```

## includes
Currently code use wildcards.  We should not mix and match, so if people want to switch we can vote and switch wholesale

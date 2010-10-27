
**Basics**
* No tabs
* "tab" == 4 spaces

**Class Structure**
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

    int _member; 
}
'''
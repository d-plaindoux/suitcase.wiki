Theses cases match object based on attributes definition and value. For this purpose this matching
proceed checking fields first and methods if nothing matches.

### Extracting values from core objects

The following example matches the string object using `String#getBytes()` accessor. This method is viewed as a simple  attribute getter.

``` java
final Matcher<Object, Integer> bytesMatcher = Matcher.create();

bytesMatcher.caseOf( Obj(Att("bytes", var)) ).then.value( (byte[] b) -> b.length );
bytesMatcher.caseOf( _ ).then.value(0);

bytesMatcher.match("Hello, World!"); // == 13
```

### Extracting values from bean objects

``` java
class Buffer {
  private final byte[] bytes;

  public Buffer(byte[] bytes) {
    this.bytes = bytes;
  }

  public byte[] getBytes() {
    return this.bytes;
  }
}
```

The previous matcher can be applied to `Buffer` objects and `bytes` is also recognized and captured during the pattern matching stage.

``` java
bytesMatcher.match(new Buffer(new byte[]{'h','e','l','l','o'}); // == 5
```

 
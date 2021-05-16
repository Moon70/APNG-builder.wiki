APNG-builder´s own PNG encoder is enabled by default.

If file size doesn´t matter (i.e. when prototyping), it can be disabled to use Java´s ImageIO as encoder, which is a lot faster.

<u>Examples:</u>

```java
ApngBuilder builder = new ApngBuilder();
builder.enablePngEncoder(false);
```


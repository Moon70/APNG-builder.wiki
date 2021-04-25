When setting the maximum number of colours, a colour quantizer reduces the number of colours of all images to that value. <u>This is a lossy transformation.</u>

<u>Examples:</u>

```java
ApngBuilder builder = new ApngBuilder();
builder.setMaximumNumberOfColours(255);
```

```java
new ApngBuilder().setMaximumNumberOfColours(255).buildPng(some-filearray, 500).savePng(new File("the-APNG-filepath"));
```


Default bit depth is 8 bit for each colour component (red/green/blue), which is 24 bit truecolour.

Reducing the bit decreases both filesize and image quality, <u>and is no longer a lossless transformation</u>.

<u>Examples:</u>

```java
ApngBuilder builder = new ApngBuilder();
builder.setNumberOfTruecolourBits(6);
```

```java
new ApngBuilder().setNumberOfTruecolourBits(5).buildPng(some-filearray, 500).savePng(new File("the-APNG-filepath"));
```


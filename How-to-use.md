***This is a draft, the interface might change !***

<u>Example 1:</u>

Create a builder object:

```java
ApngBuilder builder = new ApngBuilder();
```
Creating an APNG from an array of files:

```java
File[] files=...
Png png = builder.buildPng(files, 500);
```

This method sets a delay of 500 milliseconds to each image.

Save the APNG to disc:

```java
png.savePng(new File("the-file-path"));
```
 The same example, written in one line:

```java
new ApngBuilder().buildPng(files, 500).savePng(new File("the-file-path"));
```



<u>Example 2:</u>

A three-image-animation using different delays:

```java
ApngBuilder builder = new ApngBuilder();
Png apng = builder.buildPng(new File("the-first-image"));
apng.setDelay(100);
Png png2 = builder.buildPng(new File("the-second-image"));
png2.setDelay(200);
Png png3 = builder.buildPng(new File("the-third-image"));
png3.setDelay(300);
apng.addPng(png2);
apng.addPng(png3);
apng.savePng(new File("the-file-path"));
```



<u>Example 3:</u>

Creating an APNG from an array of files which are already in PNG format. To disable reencoding (which is default), use:

```java
builder.enableReencodePngFiles(false);
```



<u>Example 4:</u>

Creating an APNG from an array of files which are in any format that Java can read. To disable ApngBuilder´s own PNG encoder (which is default), to use Java´s ImageIO, use:

```java
builder.enablePngEncoder(false);
```




The compressed image data is split in some IMAGEDATA chunks.

The default size of 64k (65536 bytes) can be changed:

<u>Example:</u>

```java
	ApngBuilder builder = new ApngBuilder();
	builder.setImageDataChunkSize(32768);
```

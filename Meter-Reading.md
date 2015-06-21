### Quality attributes
Each meter reading can optionally contain a quality attribute, which is a bitmask of certain flags explained in the [import engine documentation](https://eadvantage.siemens.com/ieg/docs/ieg2.jsp#meterreading). The library contains an enumeration `QualityFlag` that contains the flags and a class `QualityAttribute` that stores a set of quality flags. The following example shows how to use this classes:

```java
QualityAttribute quality = new QualityAttribute();
quality.getQualityFlags().add(QualityFlag.GOOD);
quality.getQualityFlags().add(QualityFlag.AUTOMATIC_VALUE);

int value = quality.getValue();	// returns 33
```
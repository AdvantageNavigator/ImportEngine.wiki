### Optional columns
Meter readings may include the optional columns `qualityAttribute`, `description` and `beginDate`. In the upload file, optional columns are introduced in the header with the statement `optionalColumnList=`. Note that this statement must contain at least one optional column name. Otherwise, the import engine cannot parse the command file. 

### Quality attributes
Each meter reading can optionally contain a quality attribute, which is a bitmask of certain flags explained in the [import engine documentation](https://eadvantage.siemens.com/ieg/docs/ieg2.jsp#meterreading). The library contains an enumeration `QualityFlag` that contains the flags and a class `QualityAttribute` that stores a set of quality flags. The following example shows how to use this classes:

```java
QualityAttribute quality = new QualityAttribute();
quality.getQualityFlags().add(QualityFlag.GOOD);
quality.getQualityFlags().add(QualityFlag.AUTOMATIC_VALUE);

int value = quality.getValue();	// returns 33
```
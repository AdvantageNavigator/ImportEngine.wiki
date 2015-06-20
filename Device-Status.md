The following example shows how to send a device status to the Advantage Navigator import engine:

```java
ImportEngineClient client = new ImportEngineClient("testuser", "secret");

DeviceStatus status = new DeviceStatus(DeviceStatusClass.OK, "Device up and running", "1.0");
DeviceStatusCommand command = new DeviceStatusCommand(status);

String result = client.executeCommand(command);
```
For more infomation regarding to the device status command, see also the [import engine documentation](https://eadvantage.siemens.com/ieg/docs/ieg2.jsp#devicestatus).
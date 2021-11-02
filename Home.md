# Onlinesim JAVA API

Wrapper for automatic reception of SMS-messages by onlinesim.ru

## Where apikey?

You need to create an account [HERE](https://onlinesim.ru/auth/register) and go to profile to get [APIKEY](https://onlinesim.ru/v2/pages/profile)

## Installation

Require this package in your maven:

```xml
<dependecy>
  <groupId>ru.onlinesim</groupId>
  <artifactId>OnlineSimApi</artifactId>
  <version>1.0.0</version>
</dependecy>
```

or gradle

```gradle
dependencies {
	// ....
	implementation "ru.onlinesim.OnlineSimApi:gson:1.0.0"
```
## Basic Usage

```java
import ru.onlinesim.OnlineSimApi;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		Driver user = loader.{apiname}();
	}
}
```
### Params

Name | Description
| ----------------- | ------------ |
apikey | your apikey from onlinesim.ru
dev_id | your dev_id, not require
locale | locale ru or en

## API

[GetUser API](https://github.com/s00d/onlinesim-java-api/wiki/GetUser) 

[GetNumbers API](https://github.com/s00d/onlinesim-java-api/wiki/GetNumbers) 

[GetRent API](https://github.com/s00d/onlinesim-java-api/wiki/GetRent) 

[GetProxy API](https://github.com/s00d/onlinesim-java-api/wiki/GetProxy) 

[GetFree API](https://github.com/s00d/onlinesim-java-api/wiki/GetFree) 

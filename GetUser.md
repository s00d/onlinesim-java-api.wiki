[[<< go back](https://github.com/s00d/onlinesim-java-api/wiki)]

# Methods

```java
import ru.onlinesim.OnlineSimApi;

import ru.onlinesim.apis.GetUser;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		GetUser user = loader.user();
	}
}
```
# Example

```java
import ru.onlinesim.OnlineSimApi;

import ru.onlinesim.response.get_user.Balance;
import ru.onlinesim.response.get_user.Profile;

import ru.onlinesim.apis.GetUser;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		GetUser user = loader.user();
		Balance balance = user.balance();
		System.out.println(balance.toString());

		Profile profile = user.profile();
		System.out.println(profile.toString());
	}
}
```

## balance  [[docs ru](https://onlinesim.ru/docs/api/ru#getbalance)] [[docs en](https://onlinesim.ru/docs/api/en#getbalance)]

Get user balance and income

***

## profile

Get User profile

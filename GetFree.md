[[<< go back](https://github.com/s00d/onlinesim-java-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetFree.png "Workflow Diagram")

# Methods

```java
import ru.onlinesim.OnlineSimApi;

import ru.onlinesim.apis.GetFree;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		GetFree user = loader.free();
	}
}
```

# Example

```java
import ru.onlinesim.OnlineSimApi;

import ru.onlinesim.response.get_free.Country;
import ru.onlinesim.response.get_free.Message;
import ru.onlinesim.response.get_free.Number;

import ru.onlinesim.apis.GetFree;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		GetFree free = loader.free();
		ArrayList<Country> countries = free.countries();
		System.out.println(countries.toString());
		ArrayList<Number> numbers = free.numbers(7);
		System.out.println(numbers.toString());
		ArrayList<Message> messages = free.messages(7, numbers.get(0).getNumber(), 1);
		System.out.println(messages.toString());
	}
}

```

## countries [[docs ru](https://onlinesim.ru/docs/api/ru#getfreecountrylist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreecountrylist)]

Get country list

***

## numbers [[docs ru](https://onlinesim.ru/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreephonelist)]

Get numbers list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $country | 7             | country code |

***

## messages [[docs ru](https://onlinesim.ru/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreephonelist)]

Get messages

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $number | no             | phone number |
| $page| 1             | page number |

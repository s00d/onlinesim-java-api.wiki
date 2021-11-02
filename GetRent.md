[[<< go back](https://github.com/s00d/onlinesim-java-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetRent.png "Workflow Diagram")

# Methods

```java
import ru.onlinesim.OnlineSimApi;

import ru.onlinesim.apis.GetRent;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		GetRent rent = loader.rent();
	}
}
```

# Example

```java
import ru.onlinesim.OnlineSimApi;

import ru.onlinesim.response.get_rent.RentItem;
import ru.onlinesim.response.get_rent.RentItemMessage;
import ru.onlinesim.response.get_rent.Tariff;

import ru.onlinesim.apis.GetRent;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		GetRent rent = loader.rent();

		HashMap<String, Tariff> config = rent.tariffs();
		System.out.println(config.toString());
		
		RentItem number = rent.get(7, 7);
		System.out.println(number.toString());

		int tzid = number.getTzid();
		System.out.println(tzid);
		RentItem selectNumber = rent.stateOne(tzid);
		System.out.println(selectNumber.toString());
		System.out.println(selectNumber.getLastMessage().toString());
		System.out.println(selectNumber.getFirstMessage().toString());

		HashMap<java.lang.Number, RentItem> stateNumber = rent.state();
		System.out.println(stateNumber.toString());
		
		rent.close(tzid);
	}
}
```


## get [[docs ru](https://onlinesim.ru/docs/api/ru#getrentnum)] [[docs en](https://onlinesim.ru/docs/api/en#getrentnum)]

Get new rent number

| Params        | Default       | Description    |
| ------------- |:-------------:| :-------------:|
| country      | no             | country |
| days         | no             | count rent days |
| extension   | true.         | auto extension |

***

## state [[docs ru](https://onlinesim.ru/docs/api/ru#getrentstate)] [[docs en](https://onlinesim.ru/docs/api/en#getrentstate)]

Get numbers list

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru#getrentstate)] [[docs en](https://onlinesim.ru/docs/api/en#getrentstate)]

Get selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| tzid   | no            | oreration tzid |

***

## extend [[docs ru](https://onlinesim.ru/docs/api/ru#extendrentstate)] [[docs en](https://onlinesim.ru/docs/api/en#extendrentstate)]

Extend user number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| tzid   | no            | operation tzid |
| days   | no            | days count |

***

## portReload [[docs ru](https://onlinesim.ru/docs/api/ru#portreload)] [[docs en](https://onlinesim.ru/docs/api/en#portreload)]

Reload selected port

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| tzid   | no            | operation tzid |

***

## tariffs [[docs ru](https://onlinesim.ru/docs/api/ru#tariffsrent)] [[docs en](https://onlinesim.ru/docs/api/en#tariffsrent)]

Rent tariffs

***

## close [[docs ru](https://onlinesim.ru/docs/api/ru#closerentnum)] [[docs en](https://onlinesim.ru/docs/api/en#closerentnum)]

Close selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| tzid   | no            | operation tzid |

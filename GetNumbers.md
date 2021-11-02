[[<< go back](https://github.com/s00d/onlinesim-java-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetNumber.png "Workflow Diagram")

# Methods

```java
import ru.onlinesim.OnlineSimApi;

import ru.onlinesim.apis.GetNumbers;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		GetNumbers numbers = loader.numbers();
	}
}
```

# Example


```java
import ru.onlinesim.OnlineSimApi;

import ru.onlinesim.response.get_numbers.Country;
import ru.onlinesim.response.get_numbers.GetNumResult;
import ru.onlinesim.response.get_numbers.NumberItem;
import ru.onlinesim.response.get_numbers.NumberItemMessage;
import ru.onlinesim.response.get_numbers.Service;
import ru.onlinesim.response.get_numbers.Tariff;

import ru.onlinesim.apis.GetNumbers;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		GetNumbers numbers = loader.numbers();

		Tariff config = numbers.tariffs(7);
		System.out.println(config.toString());

		GetNumResult number = numbers.get('3223', 7);
		System.out.println(number.toString());

		HashMap<Integer, NumberItem> state = numbers.state("ASC");
		System.out.println(state.toString());

		numbers.close(number.getTzid());
	}
}

```

## get [[docs ru](https://onlinesim.ru/docs/api/ru#getnum)] [[docs en](https://onlinesim.ru/docs/api/en#getnum)]

Get new number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| service | no | https://onlinesim.ru/docs/api/ru#getnum |
| country | 7  | country |
| reject  | no | exclusion list |

***

## price [[docs ru](https://onlinesim.ru/docs/api/ru#getprice)] [[docs en](https://onlinesim.ru/docs/api/en#getprice)]

Get service price

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| service | no | https://onlinesim.ru/docs/api/ru#getnum |
| country | 7  | country |


***

## state [[docs ru](https://onlinesim.ru/docs/api/ru#getstate)] [[docs en](https://onlinesim.ru/docs/api/en#getstate)]

Get list number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| orderby | ASC | ASC or DESC |

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru#getstate)] [[docs en](https://onlinesim.ru/docs/api/en#getstate)]

Get selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| tzid | no | operation id |

***


## close [[docs ru](https://onlinesim.ru/docs/api/ru#setoperationok)] [[docs en](https://onlinesim.ru/docs/api/en#setoperationok)]

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| tzid | no | operation id |

***

## tariffs [[docs ru](https://onlinesim.ru/docs/api/ru#getnumbersstats)] [[docs en](https://onlinesim.ru/docs/api/en#getnumbersstats)]

List tariffs for number for service

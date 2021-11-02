[[<< go back](https://github.com/s00d/onlinesim-java-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetProxy.png "Workflow Diagram")

# Methods

```java
import ru.onlinesim.OnlineSimApi;

import ru.onlinesim.apis.GetProxy;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		GetProxy proxy = loader.proxy();
	}
}
```

# Example


```java
import ru.onlinesim.OnlineSimApi;


import ru.onlinesim.response.get_proxy.Proxy;
import ru.onlinesim.response.get_proxy.Tariff;

import ru.onlinesim.apis.GetProxy;

public class Run {
	public static void main(String[] args) {
		OnlineSimApi loader = new OnlineSimApi('apikey', 'dev_id', 'locale');
		GetProxy proxy = loader.proxy();

		Tariff tariffs = proxy.tariffs();
		System.out.println(tariffs.toString());

		Proxy myProxy = proxy.getTraffic("100MB");

		System.out.println(myProxy.toString());

		Proxy myProxyDay = proxy.getDays(7);

		System.out.println(myProxyDay.toString());

		HashMap<java.lang.Number, Proxy> list = proxy.state();

		System.out.println(list.toString());
	}
}
```

## getDays [[docs ru](https://onlinesim.ru/docs/api/ru#getproxy)] [[docs en](https://onlinesim.ru/docs/api/en#getproxy)]

Get new proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| days     | no         | days count |
| type     | no         | proxy type 'shared','sharednowait','private','privatenowait','multiport' |
| connect  | no           | connection type 'https','socks' |
| operator | no             | operator code |
| country  | no               | country |
| city     | no             | city |
| port_count | 1             | port count for muliport |

***

## getTraffic [[docs ru](https://onlinesim.ru/docs/api/ru#getproxy)] [[docs en](https://onlinesim.ru/docs/api/en#getproxy)]

Get new proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| traffic     | no         | traffic 100MB, 1GB |
| operator | no             | operator code |
| country  | no               | country |
| city     | no             | city |
| session    | no          | session for traffic |

***

## state [[docs ru](https://onlinesim.ru/docs/api/ru#getstate35)] [[docs en](https://onlinesim.ru/docs/api/en#getstate35)]

Get proxy list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| orderby   | no            | ASC or DESC |

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru#getstate35)] [[docs en](https://onlinesim.ru/docs/api/en#getstate35)]

Get selected proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| tzid   | no            | operation tzid |

***

## changeIp [[docs ru](https://onlinesim.ru/docs/api/ru#changeip)] [[docs en](https://onlinesim.ru/docs/api/en#changeip)]

Change proxy ip

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| tzid   | no            | operation tzid |

***

## changeType [[docs ru](https://onlinesim.ru/docs/api/ru#changetype)] [[docs en](https://onlinesim.ru/docs/api/en#changetype)]

Change proxy type

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| tzid   | no            | operation tzid |

***

## setComment [[docs ru](https://onlinesim.ru/docs/api/ru#setcomment)] [[docs en](https://onlinesim.ru/docs/api/en#setcomment)]

Add comment to proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| tzid   | no            | operation tzid |
| comment   | no            | comment for proxy, empty string for delete |

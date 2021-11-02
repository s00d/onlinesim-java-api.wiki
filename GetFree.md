[[<< go back](https://github.com/s00d/onlinesim-php-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetFree.png "Workflow Diagram")

# Methods

```php
$data = (new OnlineSimApi(getenv('APIKEY')))->free()->{method}();
```

# Example

```php
$request = new OnlineSimApi('apikey', 'locale', 'dev_id');
$getter = $request->free();
$country = $getter->countries();
var_dump($country->toArray());
$numbers = $getter->numbers($country->first()->country);
var_dump($numbers->toArray());
var_dump($getter->messages($numbers->first()->number)->toArray());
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
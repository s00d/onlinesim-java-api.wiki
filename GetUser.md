[[<< go back](https://github.com/s00d/onlinesim-php-api/wiki)]

# Methods

```php
$data = (new OnlineSimApi(getenv('APIKEY')))->user()->{method}();
```

# Example

```php
$request = new OnlineSimApi('apikey', 'locale', 'dev_id');
var_dump($request->user()->balance()->toArray());
```

## balance  [[docs ru](https://onlinesim.ru/docs/api/ru#getbalance)] [[docs en](https://onlinesim.ru/docs/api/en#getbalance)]

Get user balance and income

***

## profile

Get User profile

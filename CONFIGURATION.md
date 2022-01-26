This Topic will gide during configuration ("**paypalphp.conf.php**").

## Sandbox Mode
- PAYPAL-PHP can use **Paypal Sandbox API**, you just need to change the parameter **SANDBOX_MODE**.<br>
- - By default the Sandbox Mode come disable, to enable sanbox just set the parameter to **TRUE**.<br>
```php
//Sanbox Mode: ENABLE
define("SANDBOX_MODE", TRUE);

//Sandbox Mode: DISABLE
define("SANDBOX_MODE", FALSE);
```

## Debug Mode
- Debug mode show all events made on a request like cUrl Header request and Verbose.<br>
- - Debug mode comes disable by default, to enable just set the parameter to **TRUE**.<br>
```php
//Debug Mode: ENABLE
define("DEBUG_MODE", TRUE);

//Debug Mode: DISABLE
define("DEBUG_MODE", FALSE);
```

## Authentication

- ***Sandbox***
- - Replace the **__YOUR_SANDBOX_CLIENT_ID_HERE__** with your Sandbox Client App ID generated on Paypal Dev website.
- - Replace the **__YOUR_SANDBOX_SECRET_TOKEN_HERE__** with your Sandbox App Secret Token generated on Paypal Dev website.
```php
define("__CLIENT_ID_TOKEN_SANDBOX__", "__YOUR_SANDBOX_CLIENT_ID_HERE__");
define("__SECRET_TOKEN_SANDBOX__", "__YOUR_SANDBOX_SECRET_TOKEN_HERE__");
```

- ***Live***
- - Replace the **__YOUR_LIVE_CLIENT_ID_HERE__** with your Live Client App ID generated on Paypal Dev website.
- - Replace the **__YOUR_LIVE_SECRET_TOKEN_HERE__** with your Live App Secret Token generated on Paypal Dev website.
```php
define("__CLIENT_ID_TOKEN_LIVE__", "__YOUR_LIVE_CLIENT_ID_HERE__");
define("__SECRET_TOKEN_LIVE__", "__YOUR_LIVE_CLIENT_ID_HERE__");
```

## PAYMENT PREFIX
- Paypal use payment prefix to identify your business/sell on client credit card ex. **PYPL*PAYMENT_PREFIX-0080**.
- - The Identifier must have 22 digits in total, including **PYPL** that is automatic set by Paypal, your prefix, soft and the reference ID, we recommend use use only 4 digits in Prefix!
- - Change **PPHP** and save to set this configuration!
```php
define("_PAYMENT_PREFIX_", "PPHP");
```

## CURRENCY CODE
- In this configuration you can set your currency code, is current your sell currency, example: If your are in US set to USD (Dollar) and so on...
- - You can see a list of currency that paypal's support by [clicking here](https://developer.paypal.com/reference/currency-codes/).
```php
define("_PAYMENT_CURRENCY_CODE_", "USD");
```

## IPS/IPN (Instant Payment Notification)
- In this configuration you can set the url for IPS/IPN file.
- - Change the default url (https://localhost/paypal-php/ips.php) to replace.
- - Remember to se the full url (it is more safe and avoid miss-redirecting and/or attacks).
```php
define("__URL_IPS__", "https://localhost/paypal-php/ips.php");
```

## OTHERS

In progress...
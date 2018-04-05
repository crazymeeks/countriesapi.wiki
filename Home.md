# Welcome to countries package wiki!


***
## This package is only a wrapper for https://restcountries.eu/.
**Current release v3.0.0**  
### Requirements:    
1. Composer  
2. PSR-4  
3. PHP7.x


### Installation:  
1. Install this plugin using composer: `composer require crazymeeks/countries v3.0.0`  
2. After install type: `composer dump-autoload --optimize`  

### Usage:  
**Get Country by name**(e.g Philippines)  
```php
<?php
use Crazymeeks\Country;

$country = new Country;

$list_of_countries = $country->name('philippines')
                             ->get();
```
**Get Country by code**(e.g ph)  
```php
<?php
use Crazymeeks\Country;

$country = new Country;

$list_of_countries = $country->code('ph')
                             ->get();

// another way
$codes = array(
        'col', // columbia
	'no', // norway
	'ee', // estonia
);

$list_of_countries = $country->code($codes)
                             ->get();
```
**Get Country by region**(e.g Africa, Americas, Asia, Europe, Oceania)  
```php
<?php
use Crazymeeks\Country;

$country = new Country;

$list_of_countries = $country->inRegion('europe')
                             ->get();
```
**Get all countries**
```php
<?php

use Crazymeeks\Country;

$country = new Country;

$countries = $country->all();
// or
$countries = $country->get();
```
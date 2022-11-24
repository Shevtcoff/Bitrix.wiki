В файл /bitrix/.settings_extra.php нужно добавить:
```php
<?php
return array(
	'analytics_counter' => array(
		'value' => array(
			'enabled' => false
		),
		'readonly' => false,
	),
);
```
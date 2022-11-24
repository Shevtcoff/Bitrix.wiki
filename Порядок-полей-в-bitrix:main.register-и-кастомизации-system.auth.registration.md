Для настройки порядка полей в настраиваемой форме регистрации, необходимо скопировать шаблон, создать в нем result_modifier.php и указать в массиве `$arResult['SHOW_FIELDS']` порядок полей:
```php
<?
if (!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true)die();

$arResult['SHOW_FIELDS'] = array(
   'NAME',
   'LAST_NAME',
   'SECOND_NAME',
   'EMAIL',
   'LOGIN',
   'PASSWORD',
   'CONFIRM_PASSWORD',
);
?> 
```
для кастомизации системной формы регистрации, необходимо в шаблоне system.auth.registration вставить код вызова bitrix:main.register, пример template.php, подробнее
```php
if (!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true)die();
?>
<?$APPLICATION->IncludeComponent(
	"bitrix:main.register",
	"",
	Array(
		"AUTH" => "Y",
		"REQUIRED_FIELDS" => array("EMAIL","NAME","LAST_NAME"),
		"SET_TITLE" => "Y",
		"SHOW_FIELDS" => array("EMAIL","NAME","SECOND_NAME","LAST_NAME"),
		"SUCCESS_PAGE" => "",
		"USER_PROPERTY" => array(),
		"USER_PROPERTY_NAME" => "",
		"USE_BACKURL" => "Y"
	)
);?>
```
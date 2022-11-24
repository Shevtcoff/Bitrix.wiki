В .htaccess меняем/добавляем строки:
```
#RewriteCond %{REQUEST_FILENAME} !/bitrix/urlrewrite.php$
#RewriteRule ^(.*)$ /bitrix/urlrewrite.php [L]
RewriteCond %{REQUEST_FILENAME} !/filterRewrite.php$
RewriteRule ^(.*)$ /filterRewrite.php [L]
```
В файле /filterRewrite.php пишем:
```php
<?php
require_once($_SERVER["DOCUMENT_ROOT"]."/bitrix/modules/main/include/prolog.php");
use \Bitrix\Highloadblock as HL;
use \Bitrix\Main\Entity;
use \Bitrix\Main\Loader;
use \Bitrix\Main\Server;

 global $APPLICATION;
 $context = Bitrix\Main\Context::getCurrent();
 $server = $context->getServer();
 $server_array = $server->toArray();
 $currentPageUrl = $APPLICATION->GetCurPage();
 if(Loader::includeModule("highloadblock")){
     $hldata = HL\HighloadBlockTable::getById(1)->fetch();
     $hlentity = HL\HighloadBlockTable::compileEntity($hldata);
     $q = new Entity\Query($hlentity);
     $q->setSelect(array('*'));
     $q->setFilter([
         "UF_SHORT_URL"=>$currentPageUrl
     ]);
     $q->setLimit(1);
     $q->addOrder("ID", "ASC");
     $result = $q->exec();
     if($seoResPage = $result->fetch()){
         parse_str($seoResPage["UF_URL"], $_GET);          
         $_SERVER['REQUEST_URI'] = $seoResPage["UF_URL"];
         $server_array['REQUEST_URI'] = $_SERVER['REQUEST_URI'];
         $server->set($server_array);
         $context->initialize(new Bitrix\Main\HttpRequest($server, $_GET, array(), array(), $_COOKIE), $context->getResponse(), $server);
         $APPLICATION->reinitPath();
         $APPLICATION->SetCurPage($_SERVER['REQUEST_URI']); 
     }
 }
```
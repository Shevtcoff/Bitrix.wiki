## Highload API


### Инициализировать сущность в системе:
```php
use \Bitrix\Highloadblock as HL;
use \Bitrix\Main\Entity;
use Bitrix\Main\Loader;

Loader::includeModule("highloadblock");

//сначала выбрать информацию о ней из базы данных
$hldata = Bitrix\Highloadblock\HighloadBlockTable::getById($ID)->fetch();
//или по имени сущности
$resHl = \Bitrix\Highloadblock\HighloadBlockTable::getList([
  "filter" => ["=NAME" => "CFOFin"]
]);
$hldata = $resHl->fetch();

//затем инициализировать класс сущности
$hlentity = Bitrix\Highloadblock\HighloadBlockTable::compileEntity($hldata);

//Дальше можно создавать запросы с данной сущностью:
$query = new Entity\Query($hlentity);

//или использовать ее через интерфейс DataManager:
$hlDataClass = $hldata['NAME'].'Table';
$hlDataClass::getList();

//Создадим объект DataClass
$DataClass = $Entity->getDataClass();
```

### Несколько примеров работы с Highload-блоками
```php
<?
//Подготовка:
if (CModule::IncludeModule('highloadblock')) {
   $arHLBlock = Bitrix\Highloadblock\HighloadBlockTable::getById(1)->fetch();
   $obEntity = Bitrix\Highloadblock\HighloadBlockTable::compileEntity($arHLBlock);
   $strEntityDataClass = $obEntity->getDataClass();
}

//Добавление:
if (CModule::IncludeModule('highloadblock')) {
   $arElementFields = array(
      'UF_NAME' => $arPost['name'],
      'UF_MESSAGE' => $arPost['message'],
      'UF_DATETIME' => new \Bitrix\Main\Type\DateTime
   );
   $obResult = $strEntityDataClass::add($arElementFields);
   $ID = $obResult->getID();
   $bSuccess = $obResult->isSuccess();
}

//Получение списка:
if (CModule::IncludeModule('highloadblock')) {
   $rsData = $strEntityDataClass::getList(array(
      'select' => array('ID','UF_NAME','UF_MESSAGE','UF_DATETIME'),
      'order' => array('ID' => 'ASC'),
      'limit' => '50',
   ));
   while ($arItem = $rsData->Fetch()) {
      $arItems[] = $arItem;
   }
}
?>
```

### Выбор случайного значения:
```php
$q = new Entity\Query($entity);
$q->setSelect(array('*'));
$q->setFilter($arFilter);
$q->setLimit(1);
$q->registerRuntimeField(
    'RAND', array('data_type' => 'float', 'expression' => array('RAND()'))
);
$q->addOrder("RAND", "ASC");
$result = $q->exec();
```
###  Добавление / обновление элемента
```php
/Создадим объект DataClass
$DataClass = $Entity->getDataClass();
                    
//Зададим поля нового или обновляемого элемента. Если указать не все поля,
//то неуказанные поля останутся без изменения
$arBxData = array(
    'UF_KEY' => 'newKey',
    'UF_NAME' => 'newName',
    'UF_SORT' => 500,
);

if ($arParams['ID']){
    //Обновим элемент
    $result = $DataClass::update($arParams['ID'], $arBxData);
    if(!$result->isSuccess()){ //произошла ошибка
         echo implode(', ', $result->getErrorMessages()); //выведем ошибки
    }
} else {
    //Добавим новый элемент
    $result = $DataClass::add($arBxData);
    if(!$result->isSuccess()){
        echo implode(', ', $result->getErrorMessages()); //выведем ошибки
    }
    echo 'NewId:'.$result->getId();//Id нового элемента
}                          
```
### Удаление элемента
```php
//Создадим объект DataClass
$DataClass = $Entity->getDataClass();

$result = $DataClass::delete($arParams['ID']);
if(!$result->isSuccess()){ //произошла ошибка
     echo implode(', ', $result->getErrorMessages()); //выведем ошибки
} else {
   echo 'ok';
}
```
## События

если сущность Colors, то события будут выглядеть так:
```php
$eventManager->addEventHandler('', 'ColorsOnBeforeUpdate', 'OnBeforeUpdate');
$eventManager->addEventHandler('', 'ColorsOnAfterAdd', 'OnAfterAdd');
```
### Типы событий:
    OnBeforeAdd
    OnAdd
    OnAfterAdd
    OnBeforeUpdate
    OnUpdate
    OnAfterUpdate
    OnBeforeDelete
    OnDelete
    OnAfterDelete

### Примеры
#### OnBeforeAdd
```php
$eventManager = \Bitrix\Main\EventManager::getInstance();
$eventManager->addEventHandler('', 'ColorsOnBeforeAdd', 'OnBeforeAdd');
 
/**
 *
 * @param \Bitrix\Main\Entity\Event $event
 * @return \Bitrix\Main\Entity\EventResult
 */
function OnBeforeAdd(\Bitrix\Main\Entity\Event $event) {
    $entity = $event->getEntity();
    $entityDataClass = $entity->GetDataClass();
// тип события. вернет ColorsOnBeforeAdd
    $eventType = $event->getEventType();
// получаем массив полей хайлоад блока
    $arFields = $event->getParameter("fields");
//получить все доступные в этом событие данные
    $arParameters = $event->getParameters();
 
    $result = new \Bitrix\Main\Entity\EventResult();
 
//модификация данных
    if (empty($arFields['UF_FULL_DESCRIPTION'])) {
        $arFields['UF_FULL_DESCRIPTION'] = $arFields['UF_DESCRIPTION'];
        $result->modifyFields($arFields);
    }
 
// для тестирования модификации данных закомментируйте этот блок
    if (empty($arFields['UF_DESCRIPTION'])) {
        $arErrors = Array();
        $arErrors[] = new \Bitrix\Main\Entity\FieldError($entity->getField("UF_DESCRIPTION"), "Ошибка в поле UF_DESCRIPTION. Поле не должно быть пустым!");
        $result->setErrors($arErrors);
    }
 
    return $result;
}
```
#### OnAdd
```php
$eventManager = \Bitrix\Main\EventManager::getInstance();
$eventManager->addEventHandler('', 'ColorsOnAdd', 'OnAdd');
 
function OnAdd(\Bitrix\Main\Entity\Event $event) {
    $entity = $event->getEntity();
    $entityDataClass = $entity->GetDataClass();
// тип события. вернет ColorsOnAdd
    $eventType = $event->getEventType();
// поулчаем массив полей хайлоад блока
    $arFields = $event->getParameter("fields");
}
```
#### OnAfterAdd
```php
$eventManager = \Bitrix\Main\EventManager::getInstance();
$eventManager->addEventHandler('', 'ColorsOnAfterAdd', 'OnAfterAdd');
 
function OnAfterAdd(\Bitrix\Main\Entity\Event $event) {
//id добавляемого элемента
    $id = $event->getParameter("id");
 
    $entity = $event->getEntity();
    $entityDataClass = $entity->GetDataClass();
// тип события. вернет ColorsOnAfterAdd
    $eventType = $event->getEventType();
// получаем массив полей хайлоад блока
    $arFields = $event->getParameter("fields");
}
```
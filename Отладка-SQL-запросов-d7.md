### Отладка SQL-запросов

В ядре D7 для отслеживания SQL-запросов используется так называемый SQL-трекер. При использовании трекера при каждом запросе к БД в трекер записывается запрос и время начала и окончания.
```php
$connection = Bitrix\Main\Application::getConnection();
$tracker = $connection->startTracker();
// ...код с выполнением SQL-запросов...
$connection->stopTracker();
```
После вызова startTracker() и до вызова stopTracker() все запросы будут отслеживаться. Каждый запрос представлен объектом класса Bitrix\Main\Diag\SqlTrackerQuery, коллекцию которых можно получить так:
```php
foreach ($tracker->getQueries() as $query) {
var_dump($query->getSql()); // текст запроса
var_dump($query->getTrace()); // стек вызовов функций
var_dump($query->getTime()); // время выполнения запроса
}
```
Чтобы очистить данные в трекере и начать новое отслеживание, нужно вызвать startTracker() с аргументом true:

`$tracker = $connection->startTracker(true);`

Пример отслеживания запросов при получении элементов инфоблока:
```php
Bitrix\Main\Loader::includeModule('iblock');
$connection = Bitrix\Main\Application::getConnection();
$tracker = $connection->startTracker(true);
// выполняем запрос к базе данных
$query = Bitrix\Iblock\ElementTable::getList(
array(
'select' => array('ID', 'NAME'),
'filter' => array('IBLOCK_ID' => 5),
)
);
$connection->stopTracker();
Bitrix\Main\Diag\Debug::writeToFile($query->getTrackerQuery()->getSql());
```

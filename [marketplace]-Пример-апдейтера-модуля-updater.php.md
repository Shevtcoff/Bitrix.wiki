Находим в модуле вот этот файл

/bitrix/modules/Ваш модуль/updater.php

Пример файла, копирование файлов, обновление данных в БД
```php
if(IsModuleInstalled('{MODULE_ID}'))
{
    if(is_dir(dirname(__FILE__) . '/install/admin'))
        $updater->CopyFiles("install/admin", "admin/");
}
if($updater->CanUpdateDatabase())
{
    //Sample #1
    if($updater->TableExists("api_orderstatus_history"))
    {
        global $DB;
        if(!$DB->Query("SELECT `FILES` FROM `api_orderstatus_history` WHERE 1=0", true))
        {
            $updater->Query(array(
                 "MySQL" => "ALTER TABLE `api_orderstatus_history` ADD `FILES` CHAR(1) NOT NULL DEFAULT 'N' AFTER `MAIL`",
            ));
        }
    }
    //Sample #2
    if(!$updater->TableExists("api_orderstatus_file"))
    {
        $updater->Query(array(
             "MySQL" => "CREATE TABLE `api_orderstatus_file` (
                              `ID` INT(11) NOT NULL AUTO_INCREMENT,
                              `ORDER_ID` INT(11) NULL DEFAULT NULL,
                              `FILE_ID` VARCHAR(255) NULL DEFAULT NULL,
                              PRIMARY KEY (`ID`)
                            );",
        ));
    }
    //Sample #3
    if($updater->TableExists("api_reviews"))
    {
        $updater->Query(array(
             "MySQL" => "ALTER TABLE `api_reviews` ADD `IBLOCK_ID` INT(11) NOT NULL AFTER `THUMBS_DOWN`",
        ));
    }
    //Sample #4
    if($updater->TableExists("b_iblock_element_property"))
    {
        if(!$DB->IndexExists("b_iblock_element_property", array("VALUE_NUM", "IBLOCK_PROPERTY_ID")))
        {
            $updater->Query(array(
                 "MySQL"  => "CREATE INDEX ix_iblock_element_prop_num ON b_iblock_element_property(VALUE_NUM, IBLOCK_PROPERTY_ID)",
                 "MSSQL"  => "CREATE INDEX IX_B_IBLOCK_ELEMENT_PROPERTY_4 ON B_IBLOCK_ELEMENT_PROPERTY(VALUE_NUM, IBLOCK_PROPERTY_ID)",
                 "Oracle" => "CREATE INDEX IX_IBLOCK_ELEMENT_PROP_NUM ON B_IBLOCK_ELEMENT_PROPERTY(VALUE_NUM, IBLOCK_PROPERTY_ID)",
            ));
        }
    }
    //Sample #5
    if($updater->TableExists("b_iblock_property"))
    {
        if(!$DB->IndexExists("b_iblock_property", array("UPPER(\"CODE\")")))
        {
            $updater->Query(array(
                 "Oracle" => "CREATE INDEX ix_iblock_property_2 ON B_IBLOCK_PROPERTY(UPPER(CODE))",
            ));
        }
    }
}
```
Особенность для замены или выполнения каких-то действий(кроме копирования) с файлами обновления, их путь отличается от пути сайта и располагаются в папке обновлений

/bitrix/updates/update_mСлучайный код/Ваш модуль

для получения данного путь в файле updater.php к файлам обновления можно через свойство `$updater->curModulePath`
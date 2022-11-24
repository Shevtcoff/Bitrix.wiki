### пример получения $rootActivity для элемента инфоблока
```php
\Bitrix\Main\Loader::includeModule('bizproc');

$bpRes = Bitrix\Bizproc\WorkflowInstanceTable::Getlist([
    'filter' => [
        'DOCUMENT_ID' => 2659480
    ],
]);
$bpAr = $bpRes->Fetch();
$runtime = CBPRuntime::GetRuntime();
$persister = CBPWorkflowPersister::GetPersister();
$workflow = $runtime->GetWorkflow($bpAr['ID'], true);
$rootActivity = $workflow->GetActivityByName('Template');
//save varible
$rootActivity->SetVariable("APPROVAL_TZ_INT_MANAGER", "user_{$projRuk}");

    // Исправляем PHP код в БП
if ($phpCodeActivity = $workflow->GetActivityByName('A10541_57253_10811_85775')) {
   $phpCodeActivity->ExecuteCode = '$rootActivity = $this->GetRootActivity();';
   $phpCodeActivity->Save();
}
$result = $persister->SaveWorkflow($rootActivity, true);
```
### Получение списка входных параметров
```php
\Bitrix\Main\Loader::includeModule("bizproc");

$doc_id = 2843590; // id элемента инфоблока
$bpRes = Bitrix\Bizproc\WorkflowInstanceTable::Getlist([
    'filter' => [
        'DOCUMENT_ID' => $doc_id
    ],
]);
$bpAr = $bpRes->Fetch();
$runtime = CBPRuntime::GetRuntime();
$workflow = $runtime->GetWorkflow($bpAr['ID'], true);
$rootActivity = $workflow->GetActivityByName('Template');

$reader = function & ($object, $property) {
    $value = & Closure::bind(function & () use ($property) {
        return $this->$property;
    }, $object, $object)->__invoke();

    return $value;
};
$arProperties    = &$reader($rootActivity, 'arProperties');
var_dump($arProperties);

$arVariables    = &$reader($rootActivity, 'arVariables');
var_dump($arVariables);
```
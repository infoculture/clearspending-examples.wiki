<a name="contents"><h1>Разделы</h1></a>
* [Быстрая справка](#quick-start)
* [Субсидии](#subsidies)
    - [Источник данных по субсидиям](#subs-source)
    - [Описание фильтров для субсидий](#subs-filters)
    - [Документация к структуре данных](#subs-docs)
    - [Добавленные поля по субсидиям](#subs-added-fields)
* [Организации](#organizations)
    - [Распределители](#distributors)
    - [Получатели](#receivers)

<a name="quick-start"><h1>Быстрая справка</h1></a>
**Эндпойнты**  
* Субсидии: https://api.sub.clearspending.ru/v1/subsidy/
* Распределители: https://api.sub.clearspending.ru/v1/distributor/
* Получатели: https://api.sub.clearspending.ru/v1/receiver/

**Получить субсидию по реестровому номеру**  
https://api.sub.clearspending.ru/v1/subsidy/{regNum}/  
Например: https://api.sub.clearspending.ru/v1/subsidy/72516003001

**Получить распределителя по реестровому коду**  
https://api.sub.clearspending.ru/v1/distributor/{code}/  
Например: https://api.sub.clearspending.ru/v1/distributor/00100069

**Получить получателя по реестровому коду**  
https://api.sub.clearspending.ru/v1/receiver/{code}/  
Например: https://api.sub.clearspending.ru/v1/receiver/00100386

<a name="subsidies"><h1>Субсидии</h1></a>
**Адрес:** https://api.sub.clearspending.ru/v1/subsidy/

Получить данные конкретного соглашения по реестровому номеру:  
https://api.sub.clearspending.ru/v1/subsidy/{regNum}/  
Например: https://api.sub.clearspending.ru/v1/subsidy/72516003001

<a name="subs-source"><h2>Источник данных по субсидиям</h2></a> 
Данные о федеральных субсидиях взяты из [Реестра соглашений](https://bit.ly/2SlJavp), публикуемого Федеральным Казначейством России в системе ЕПБС. API проекта в целом сохраняет структуру данных Реестра, однако в нее добавлены дополнительные корректирующие поля.

<a name="subs-filters"><h2>Описание фильтров для субсидий</h2></a>
* **info_code** Фильтр по коду вида соглашения. Пример: https://api.sub.clearspending.ru/v1/subsidy/?info_code=123

|Код|Значение|
|---|---|
|121|Соглашения (договора), заключенные ГРБС о предоставлении субсидий из федерального бюджета|
|123|Соглашения, заключенные ГРБС о предоставлении межбюджетных трансфертов из федерального бюджета бюджетам субъектов РФ|
|130|Нормативно правовой акт|

* **plans_kbk** Фильтр по КБК. Пример: https://api.sub.clearspending.ru/v1/subsidy/?plans_kbk=72504122210165080821
* **info_regNum** Фильтр по реестровому номеру субсидии. Пример: https://api.sub.clearspending.ru/v1/subsidy/?info_regNum=72516003001 (Аналог запроса GET)
* **info_sum** Фильтр по сумме субсидии. Значение передается как диапазон между минимальной и максимальной суммой в формате `минимальная_сумма:максимальная_сумма`. Пример: https://api.sub.clearspending.ru/v1/subsidy/?info_sum=10000:20000
* **receiver_inn** Фильтр по ИНН получателя субсидии. Пример: https://api.sub.clearspending.ru/v1/subsidy/?receiver_inn=7729082090
* **receiver_codeBudgetreg** Фильтр по реестровому коду получателя субсидии. Пример: https://api.sub.clearspending.ru/v1/subsidy/?receiver_codeBudgetreg=00100386
* **receiver_kpp** Фильтр по КПП получателя субсидии. Имеет смысл использовать в сочетании с ИНН. Пример: https://api.sub.clearspending.ru/v1/subsidy/?receiver_inn=7729082090&receiver_kpp=772901001
* **receiver_localAddress_regionCodeFixed** Фильтр по коду региона получателя субсидии. Пример:
https://api.sub.clearspending.ru/v1/subsidy/?receiver_localAddress_regionCodeFixed=02
* **grbs_kbkInput** Фильтр по коду ГРБС. Пример: https://api.sub.clearspending.ru/v1/subsidy/?grbs_kbkInput=007
* **grbs_codeBudgetreg** Фильтр по реестровому коду распределителя. Пример: https://api.sub.clearspending.ru/v1/subsidy/?grbs_codeBudgetreg=00100069
* **grbs_inn** Фильтр по реестровому коду распределителя. Пример: https://api.sub.clearspending.ru/v1/subsidy/?grbs_inn=7707780887
* **grbs_kpp** Фильтр по реестровому коду распределителя. Имеет смысл использовать в сочетании с ИНН. Пример: https://api.sub.clearspending.ru/v1/subsidy/?grbs_inn=7707780887&grbs_kpp=770701001
* **info_dateAgreem** Фильтр по дате подписания соглашения. Значение передается в формате `ГГГГ-ММ-ДД:ГГГГ-ММ-ДД`. Пример: https://api.sub.clearspending.ru/v1/subsidy/?info_dateAgreem=2015-12-31:2016-12-31
* **info_dateUpdate** Фильтр по дате обновления. Принимает значение в формате `ГГГГ-ММ-ДД:ГГГГ-ММ-ДД`. Пример: https://api.sub.clearspending.ru/v1/subsidy/?info_dateUpdate=2018-12-01:2018-12-06
* **info_endDate** Фильтр по дате окончания действия соглашения. Значение передается в формате `ГГГГ-ММ-ДД:ГГГГ-ММ-ДД`. Пример: https://api.sub.clearspending.ru/v1/subsidy/?info_endDate=2015-12-31:2016-12-31

<a name="subs-docs"><h2>Документация к структуре данных</h2></a>
С документацией по структуре данных и значениям полей в выдаче можно ознакомиться на сайте публикатора в [Паспорте данных по субсидиям](https://bit.ly/2AiVu8J). Основная часть структуры исходных данных, а также названия исходных полей сохранены и в этом проекте.

<a name="subs-added-fields"><h2>Добавленные поля</h2></a>
В целях коррекции заведомо неправильных значений или упрощения структуры исходных данных в базу проекта были добавлены вспомогательные поля, которых нет в исходных данных.

|Поле|Значение|
|---|---|
|`grbs.codeBudgetreg`|Код распределителя по Сводному реестру. Поле соответствует исходному атрибуту `grbs.codeReestr` и добавлено с целью унификации формата значений, содержащихся в исходном поле|
|`receiver.codeBudgetreg`|Код получателя по Сводному реестру. Поле соответствует исходному атрибуту `receiver.codeReestr` и добавлено потому, что в исходное поле зачастую остается незаполненным. В таких случаях корректирующее поле по возможности заполняется реестровым кодом, взятым напрямую из Сводного реестра через связку по ИНН-КПП|
|`receiver.localAddress.regionCodeFixed`|Код региона получателя субсидии. Это поле корректирует значения исходного `receiver.localAddress.regionCode`, который во многих случаях содержит неправильные значения. Это поле заполняется на основании анализа  более корректных (но менее унифицированных) значений, указанных в поле `receiver.localAddress.regionName`|
|`plansNormalized`|Поле, унифицирующее структуру для данных, содержащихся в исходных полях `plansSubject` и `plans`|
|`plansNormalized.sumLastYrExec`|Сумма исполненного обязательства прошлых лет|
|`plansNormalized.sumLastYrNexec`|Сумма неисполненного обязательства прошлых лет|
|`plansNormalized.purpose`|Текстовое пояснение цели и направления расходования средств|
|`plansNormalized.kbkCode`|КБК по которому предусмотрены ЛБО на предоставление субсидии|
|`plansNormalized.byYear`|Детализация по годам|
|`plansNormalized.byYear.[ГОД].total`|Общая сумма за год|
|`plansNormalized.byYear.[ГОД].byMonth`|Детализация по месяцам|

<a name="organizations"><h1>Организации</h1></a>
Источник данных

Что такое получатели и распределители. Разница между ГРБС и распределителем

Документация на сайте источника



Добавленные поля

<a name="distributors"><h2>Распределители</h2></a>
https://api.sub.clearspending.ru/v1/distributor/
* **grbs_code** Фильтрация по коду ГРБС. Пример: https://api.sub.clearspending.ru/v1/distributor/?grbs_code=007
* **ogrn** Фильтрация по ОГРН. Пример: https://api.sub.clearspending.ru/v1/distributor/?ogrn=1127746554320
* **orgTypeCode** Фильтрация по коду типа организации. Пример: https://api.sub.clearspending.ru/v1/distributor/?orgTypeCode=03

|Код|Значение|
|---|---|
|01|Федеральный орган государственной власти, федеральный государственный орган, орган государственной власти субъекта Российской Федерации, государственный орган субъекта Российской Федерации, орган местного самоуправления, в том числе его территориальные органы|
|02|Орган управления государственным внебюджетным фондом|
|03|Учреждение|
|05|Унитарное предприятие|
|09|Государственная корпорация, государственная компания|
|20|Иные юридические лица, иные неучастники бюджетного процесса|
|22|Центральный банк Российской Федерации (Банк России)|

* **statusName** Фильтрация по статусу организации. Варианты: `действующая`, `недействующая`, `Специальные указания`. Пример: https://api.sub.clearspending.ru/v1/distributor/?statusName=действующая
* **code** Фильтрация по коду организации в Сводном реестре. Пример: https://api.sub.clearspending.ru/v1/distributor/?code=00100069
* **inn** Фильтрация по ИНН. Пример: https://api.sub.clearspending.ru/v1/distributor/?inn=7707780887
* **kpp** Фильтрация по КПП. Фактически имеет смысл только в сочетании с ИНН. Пример: https://api.sub.clearspending.ru/v1/distributor/?inn=7707780887&kpp=770701001

### Возможны операции:
* **search** Полнотекстовый поиск по наименованию, ИНН или реестровому коду распределителя. Пример: https://api.sub.clearspending.ru/v1/distributor/?search=минфин
* **sort** Сортировка по количеству и сумме распределенных и полученных субсидий. По умолчанию сортировка производится по возрастанию. Для сортировки по убыванию необходимо добавить в запрос параметр `desc=True`.

|Поле сортировки|Значение|
|---|---|
|subsDistributedTotalCount|Количество распределенных субсидий|
|subsDistributedTotalSum|Сумма распределенных субсидий|
|subsReceivedTotalCount|Количество полученных субсидий|

Примеры сортировки:
* https://api.sub.clearspending.ru/v1/distributor/?orgTypeCode=03&sort=subsDistributedTotalCount
* https://api.sub.clearspending.ru/v1/distributor/?orgTypeCode=03&sort=subsDistributedTotalCount&desc=True

<a name="receivers"><h2>Получатели</h2></a>
https://api.sub.clearspending.ru/v1/receiver/
* **search** Полнотекстовый поиск по наименованию, ИНН или реестровому коду распределителя. Пример: https://api.sub.clearspending.ru/v1/distributor/?search=минфин
* **regionCode** Фильтрация по коду региона получателя. Пример: https://api.sub.clearspending.ru/v1/receiver/?regionCode=02
* **ogrn** Фильтрация по ОГРН. Пример: https://api.sub.clearspending.ru/v1/receiver/?ogrn=1037700258694
* **orgTypeCode** Фильтрация по коду типа организации. Пример: https://api.sub.clearspending.ru/v1/receiver/?orgTypeCode=03

|Код|Значение|
|---|---|
|01|Федеральный орган государственной власти, федеральный государственный орган, орган государственной власти субъекта Российской Федерации, государственный орган субъекта Российской Федерации, орган местного самоуправления, в том числе его территориальные органы|
|02|Орган управления государственным внебюджетным фондом|
|03|Учреждение|
|05|Унитарное предприятие|
|09|Государственная корпорация, государственная компания|
|20|Иные юридические лица, иные неучастники бюджетного процесса|
|22|Центральный банк Российской Федерации (Банк России)|

* **statusName** Фильтрация по статусу организации. Варианты: `действующая`, `недействующая`, `Специальные указания`. Пример: https://api.sub.clearspending.ru/v1/receiver/?statusName=Специальные%20указания
* **code** Фильтрация по коду организации в Сводном реестре. Пример: https://api.sub.clearspending.ru/v1/receiver/?code=00100386
* **inn** Фильтрация по ИНН. Пример: https://api.sub.clearspending.ru/v1/receiver/?inn=7729082090
* **kpp** Фильтрация по КПП. Фактически имеет смысл только в сочетании с ИНН. Пример: https://api.sub.clearspending.ru/v1/receiver/?inn=7729082090&kpp=772901001


### Возможны операции:
* **search** Полнотекстовый поиск по наименованию, ИНН или реестровому коду получателя. Пример: https://api.sub.clearspending.ru/v1/receiver/?search=мгу
* **sort** Сортировка по количеству полученных субсидий (`subsReceivedTotalCount`). По умолчанию сортировка производится по возрастанию. Для сортировки по убыванию необходимо добавить в запрос параметр `desc=True`.

Примеры сортировки:
* https://api.sub.clearspending.ru/v1/receiver/?orgTypeCode=03&sort=subsReceivedTotalCount
* https://api.sub.clearspending.ru/v1/receiver/?orgTypeCode=03&sort=subsReceivedTotalCount&desc=True








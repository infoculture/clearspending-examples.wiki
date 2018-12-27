# Разделы
* [Быстрая справка](https://github.com/infoculture/clearspending-examples/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-API-%D0%A4%D0%B5%D0%B4%D0%B5%D1%80%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D1%81%D1%83%D0%B1%D1%81%D0%B8%D0%B4%D0%B8%D0%B8#%D0%91%D1%8B%D1%81%D1%82%D1%80%D0%B0%D1%8F-%D1%81%D0%BF%D1%80%D0%B0%D0%B2%D0%BA%D0%B0)
* [Субсидии](https://github.com/infoculture/clearspending-examples/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-API-%D0%A4%D0%B5%D0%B4%D0%B5%D1%80%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D1%81%D1%83%D0%B1%D1%81%D0%B8%D0%B4%D0%B8%D0%B8#%D0%A1%D1%83%D0%B1%D1%81%D0%B8%D0%B4%D0%B8%D0%B8)
* [Распределители](https://github.com/infoculture/clearspending-examples/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-API-%D0%A4%D0%B5%D0%B4%D0%B5%D1%80%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D1%81%D1%83%D0%B1%D1%81%D0%B8%D0%B4%D0%B8%D0%B8#%D0%A0%D0%B0%D1%81%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D0%B8)
* [Получатели](https://github.com/infoculture/clearspending-examples/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-API-%D0%A4%D0%B5%D0%B4%D0%B5%D1%80%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D1%81%D1%83%D0%B1%D1%81%D0%B8%D0%B4%D0%B8%D0%B8#%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B0%D1%82%D0%B5%D0%BB%D0%B8)

# Быстрая справка
### Эндпойнты
* Субсидии: https://api.sub.clearspending.ru/v1/subsidy/
* Распределители: https://api.sub.clearspending.ru/v1/distributor/
* Получатели: https://api.sub.clearspending.ru/v1/receiver/

### Получить субсидию по реестровому номеру
https://api.sub.clearspending.ru/v1/subsidy/{regNum}/

**Например**: https://api.sub.clearspending.ru/v1/subsidy/72516003001

### Получить распределителя по реестровому коду
https://api.sub.clearspending.ru/v1/distributor/{code}/

**Например**: https://api.sub.clearspending.ru/v1/distributor/00100069

### Получить получателя по реестровому коду
https://api.sub.clearspending.ru/v1/receiver/{code}/

**Например**: https://api.sub.clearspending.ru/v1/receiver/00100386

# Субсидии

###Источник данных
Данные о федеральных субсидиях взяты из [Реестра соглашений](https://bit.ly/2SlJavp), публикуемого Федеральным Казначейством России в системе ЕПБС. API проекта в целом сохраняет структуру данных Реестра, однако в нее добавлены дополнительные корректирующие поля.

###GET
Получить данные конкретного соглашения по реестровому номеру:
https://api.sub.clearspending.ru/v1/subsidy/{regNum}/

Например: https://api.sub.clearspending.ru/v1/subsidy/72516003001

### Описание фильтров


Документация на сайте источника
Паспорт данных по субсидиям в ЕПБС https://bit.ly/2AiVu8J

Добавленные поля

https://api.sub.clearspending.ru/v1/subsidy/

# Распределители и получатели
Источник данных

Что такое получатели и распределители. Разница между ГРБС и распределителем

Документация на сайте источника



Добавленные поля

## Распределители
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

## Получатели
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








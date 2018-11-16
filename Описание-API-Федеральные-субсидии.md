## Субсидии
http://subsidyapi.h5.crftr.net/v1/subsidy/

Получение полного субсидии по реестровому номеру соглашения (содержится в поле info.regNum):	
http://subsidyapi.h5.crftr.net/v1/subsidy/{РЕЕСТРОВЫЙ НОМЕР}
	
Пример: http://subsidyapi.h5.crftr.net/v1/subsidy/06914003000

### Фильтры	
**info_dateAgreem** - дата заключения соглашения (указывается диапазоном гггг-мм-дд:гггг-мм-дд)	

Пример: http://subsidyapi.h5.crftr.net/v1/subsidy/?info_dateAgreem=2017-01-01:2017-07-31

**receiver_inn** - ИНН получателя субсидии
	
**grbs_kbkInput** - Код ГРБС	

**info_sum** Сумма субсидии (указывается диапазоном минимальная:максимальная)	

**receiver_codeBudgetreg** - Реестровый код получателя согласно Сводному реестру участников и неучастников бюджетного процесса
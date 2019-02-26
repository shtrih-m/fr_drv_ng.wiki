## Методы, которые, вероятнее всего, нигде уже не используются

### Дамп
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`DampRequest`](#group___old_1gad4c9f5c93336300f13f8088da041bd6f)`()`            | Запрос дампа.
`public int `[`GetData`](#group___old_1ga5c4e6bdc276abc65fb1c077f08fd0202)`()`            | Получить данные.
`public int `[`InterruptDataStream`](#group___old_1ga389b74d603745cfd985c2d97223564e6)`()`            | Прервать выдачу данных.

### Фискальная память
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`Fiscalization`](#group___old_1ga782341fd90da3bbd1eab920a3b288e5e)`()`            | Фискализация.
`public int `[`FiscalReportForDatesRange`](#group___old_1ga15d918a807462c245523cd4fde3e8888)`()`            | Фискальный отчёт по диапазону дат.
`public int `[`FiscalReportForSessionRange`](#group___old_1ga0f1269bde4be8e69c1c9c2638564bcea)`()`            | Фискальный отчёт по диапазону смен.
`public int `[`GetFiscalizationParameters`](#group___old_1gaea0f85e87da3d497040b42d3b973e6aa)`()`            | Получить параметры фискализации.
`public int `[`GetFMRecordsSum`](#group___old_1ga658abe1e10326e129037ff9154cd2676)`()`            | Получить сумму записей ФП.
`public int `[`GetLastFMRecordDate`](#group___old_1ga9f6aafc407213c9ea3f282f47eabac58)`()`            | Получить дату последней записи в ФП.
`public int `[`GetRangeDatesAndSessions`](#group___old_1ga155d1568b0847c96d2f4a4e2b1bfa51b)`()`            | Получить диапазон дат и смен.
`public int `[`InitFM`](#group___old_1ga8e667a66a81d9a8e463a43fad718addc)`()`            | Инициализировать ФП.
`public int `[`InterruptFullReport`](#group___old_1ga552d8089056b8195812c5c6c6b8e62d6)`()`            | Прервать полный отчёт.


### Лицензия и заводской номер
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`ReadFeatureLicenses`](#group___old_1ga14f05053d75331956915a4cd046e7c63)`()`            | Прочитать лицензию из ККМ.
`public int `[`ReadLicense`](#group___old_1ga7ff9ac1e449b278f8c79888b0b8e0e5b)`()`            | Прочитать лицензию.
`public int `[`SetSerialNumber`](#group___old_1gaeee108d4d216efc6bafdbfe7021d81e0)`()`            | Установить заводской номер.
`public int `[`WriteFeatureLicenses`](#group___old_1gab0c71eb95f9b1a5625eaa8b52d879711)`()`            | Записать лицензию в ККМ.
`public int `[`WriteLicense`](#group___old_1ga73ff138daa3ff998228b3f09fdf6bd21)`()`            | Записать лицензию.

## Members

#### `public int `[`DampRequest`](#group___old_1gad4c9f5c93336300f13f8088da041bd6f)`()` <a name="group___old_1gad4c9f5c93336300f13f8088da041bd6f"></a>

Запрос дампа.

Посылает в ККМ запрос передачи данных от указанного в свойстве [DeviceCode](#group___properties_1gad7c51d2b274bf1494a0d60720ac94d10) устройства.

Работает в любом режиме, кроме 1 – независимо от запроса к ФП или другому устройству. Переводит ККМ в режим 1.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль ЦТО или пароль системного администратора (в случае, если пароль ЦТО не установлен),

* [DeviceCode](Properties#group___properties_1gad7c51d2b274bf1494a0d60720ac94d10) - код внутреннего устройства ККМ.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

#### Returns
Код ошибки

#### `public int `[`Fiscalization`](#group___old_1ga782341fd90da3bbd1eab920a3b288e5e)`()` <a name="group___old_1ga782341fd90da3bbd1eab920a3b288e5e"></a>

Фискализация.

Команда фискализации (перерегистрации) ККМ, при которой устанавливается стандартный номер РНМ (10 символов).

Работает в режимах 4, 5, 7 и 9.Переводит ККМ в режим 5 в случае неправильного пароля налогового инспектора.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль налогового инспектора,

* [NewPasswordTI](Properties#group___properties_1ga0bde93863a3542c7504c547c8eebd0c5) - новый пароль налогового инспектора;,

* [RNM](Properties#group___properties_1gab0ab67d93a73bd04342af7fc26c334c2) - регистрационный номер ККМ,

* [INN](Properties#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) - идентификационный номер налогоплательщика владельца ККМ.

Модифицируемые свойства:

* [RegistrationNumber](Properties#group___properties_1gad883d00ab08f0c16eabfbb842524a7d6) - номер фискализации (перерегистрации),

* [FreeRegistration](Properties#group___properties_1ga874f4db4e827ed2dc7f5f810a910ce31) - число оставшихся свободных перерегистраций в ФП

* [SessionNumber](Properties#group___properties_1gaf553f965df1812894895877cb4d43da0) - номер последней перед фискализацией (перерегистрацией) смены,

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - дата фискализации (перерегистрации).

#### Returns
Код ошибки

#### `public int `[`FiscalReportForDatesRange`](#group___old_1ga15d918a807462c245523cd4fde3e8888)`()` <a name="group___old_1ga15d918a807462c245523cd4fde3e8888"></a>

Фискальный отчёт по диапазону дат.

Команда печати фискального отчета типа [ReportType](Properties#group___properties_1ga54b90800c63e7744a7d1c5485f7568ae) (короткий или полный), начиная с даты [FirstSessionDate](Properties#group___properties_1ga72e84737db283fbd9ccd3b39f92b1345) по дату [LastSessionDate](Properties#group___properties_1ga0827c6858dc5645a6939c3a037b7ceba).

Работает в режимах 4, 5, 7 и 9. Переводит ККМ в режим 5 в случае неправильного пароля налогового инспектора. В начале фазы печати полного отчета переводит ККМ в режим 11 , после окончания печати ((нормального или инициированного командой прерывания полного отчета) восстанавливается прежний режим работы.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль налогового инспектора,

* [ReportType](Properties#group___properties_1ga54b90800c63e7744a7d1c5485f7568ae) - тип фискального отчета (короткий или полный),

* [FirstSessionDate](Properties#group___properties_1ga72e84737db283fbd9ccd3b39f92b1345) - дата стартовой смены фискального отчета,

* [LastSessionDate](Properties#group___properties_1ga0827c6858dc5645a6939c3a037b7ceba) - дата последней смены фискального отчета.

Модифицируемые свойства:

* [FirstSessionDate](Properties#group___properties_1ga72e84737db283fbd9ccd3b39f92b1345) - дата стартовой смены фискального отчета,

* [LastSessionDate](Properties#group___properties_1ga0827c6858dc5645a6939c3a037b7ceba) - дата последней смены фискального отчета,

* [FirstSessionNumber](Properties#group___properties_1gaaf6a0033038909ddbef52c00ab5b1b2c) - номер стартовой смены, имеющейся в ФП и попавшей в запрашиваемый диапазон,

* [LastSessionNumber](Properties#group___properties_1ga6a55f42fec0fe611a871c8ec6629e0db) - номер завершающей смены, имеющейся в ФП и попавшей в запрашиваемый диапазон.

#### Returns
Код ошибки

#### `public int `[`FiscalReportForSessionRange`](#group___old_1ga0f1269bde4be8e69c1c9c2638564bcea)`()` <a name="group___old_1ga0f1269bde4be8e69c1c9c2638564bcea"></a>

Фискальный отчёт по диапазону смен.

Команда печати фискального отчета типа [ReportType](Properties#group___properties_1ga54b90800c63e7744a7d1c5485f7568ae) (короткий или полный), начиная с номера смены [FirstSessionNumber](Properties#group___properties_1gaaf6a0033038909ddbef52c00ab5b1b2c) по номер смены [LastSessionNumber](Properties#group___properties_1ga6a55f42fec0fe611a871c8ec6629e0db).

Работает в режимах 4, 5, 7 и 9. Переводит ККМ в режим 5 в случае неправильного пароля налогового инспектора. В начале фазы печати полного отчета переводит ККМ в режим 11 , после окончания печати ((нормального или инициированного командой прерывания полного отчета) восстанавливается прежний режим работы.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль налогового инспектора,

* [ReportType](Properties#group___properties_1ga54b90800c63e7744a7d1c5485f7568ae) - тип фискального отчета (короткий или полный),

* [FirstSessionNumber](Properties#group___properties_1gaaf6a0033038909ddbef52c00ab5b1b2c) - номер стартовой смены фискального отчета,

* [LastSessionNumber](Properties#group___properties_1ga6a55f42fec0fe611a871c8ec6629e0db) - номер последней смены фискального отчета.

Модифицируемые свойства:

* [FirstSessionDate](Properties#group___properties_1ga72e84737db283fbd9ccd3b39f92b1345) - дата стартовой смены фискального отчета,

* [LastSessionDate](Properties#group___properties_1ga0827c6858dc5645a6939c3a037b7ceba) - дата последней смены фискального отчета,

* [FirstSessionNumber](Properties#group___properties_1gaaf6a0033038909ddbef52c00ab5b1b2c) -номер стартовой смены, имеющейся в ФП и попавшей в запрашиваемый диапазон,

* [LastSessionNumber](Properties#group___properties_1ga6a55f42fec0fe611a871c8ec6629e0db) - номер завершающей смены, имеющейся в ФП и попавшей в запрашиваемый диапазон.

#### Returns
Код ошибки

#### `public int `[`GetData`](#group___old_1ga5c4e6bdc276abc65fb1c077f08fd0202)`()` <a name="group___old_1ga5c4e6bdc276abc65fb1c077f08fd0202"></a>

Получить данные.

Команда запроса данных.

Работает только в режиме 1. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

Модифицируемые свойства:

* [DeviceCode](Properties#group___properties_1gad7c51d2b274bf1494a0d60720ac94d10) - код устройства, от которого поступают данные,

* [DeviceCodeDescription](Properties#group___properties_1gac11c8c2af183bd1fc41730ce208a908a) - описание кода устройства, от которого поступают данные,

* [DataBlockNumber](Properties#group___properties_1gacc89be6ef19ff11f31fff204cb2509f9) - номер блока данных,

* [DataBlock](Properties#group___properties_1ga7913507dc093d5bb1d82d49947f89387) - сами данные, поступившие от устройства.

#### Returns
Код ошибки

#### `public int `[`GetFiscalizationParameters`](#group___old_1gaea0f85e87da3d497040b42d3b973e6aa)`()` <a name="group___old_1gaea0f85e87da3d497040b42d3b973e6aa"></a>

Получить параметры фискализации.

Команда запроса параметров фискализации (перерегистрации) номер [RegistrationNumber](Properties#group___properties_1gad883d00ab08f0c16eabfbb842524a7d6).

Работает в режимах 4 и 5. Переводит ККМ в режим 5 в случае неправильного пароля налогового инспектора.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль налогового инспектора,

* [RegistrationNumber](Properties#group___properties_1gad883d00ab08f0c16eabfbb842524a7d6) - номер фискализации (перерегистрации).

Модифицируемые свойства:

* [NewPasswordTI](Properties#group___properties_1ga0bde93863a3542c7504c547c8eebd0c5) - пароль налогового инспектора фискализации (перерегистрации),

* [RNM](Properties#group___properties_1gab0ab67d93a73bd04342af7fc26c334c2) - РНМ фискализации (перерегистрации),

* [INN](Properties#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) – ИНН фискализации (перерегистрации),

* [SessionNumber](Properties#group___properties_1gaf553f965df1812894895877cb4d43da0) – номер последней смены, закрытой перед фискализацией (перерегистрацией),

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - дата фискализации (перерегистрации).

#### Returns
Код ошибки

#### `public int `[`GetFMRecordsSum`](#group___old_1ga658abe1e10326e129037ff9154cd2676)`()` <a name="group___old_1ga658abe1e10326e129037ff9154cd2676"></a>

Получить сумму записей ФП.

Команда запроса суммы записей ФП.

Работает в режиме 4. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль администратора или системного администратора,

* [TypeOfSumOfEntriesFM](Properties#group___properties_1ga15bf4da50ad8b73df6b8e524701b0779) - тип запроса (запрос суммы всех записей ФП или запрос суммы записей ФП после последней перерегистрации).

Модифицируемые свойства:

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) – сумму сменных итогов продаж,

* [Summ2](Properties#group___properties_1gae72561e31be15f48c238c6d405237446) – сумму сменных итогов покупок (0 - если в ККМ не установлена ФП2),

* [Summ3](Properties#group___properties_1ga6aa74e872033dd4becbfb8a7eb10fec8) – сумму сменных итогов возвратов продаж (0 - если в ККМ не установлена ФП2),

* [Summ4](Properties#group___properties_1ga1427c65b8ab695dc9acfe81b6ad29a7c) – сумму сменных итогов возвратов покупок (0 - если в ККМ не установлена ФП2).

#### Returns
Код ошибки

#### `public int `[`GetLastFMRecordDate`](#group___old_1ga9f6aafc407213c9ea3f282f47eabac58)`()` <a name="group___old_1ga9f6aafc407213c9ea3f282f47eabac58"></a>

Получить дату последней записи в ФП.

Запрос даты последней записи в ФП.

Работает в режимах 4, 5, 6, 7 и 9. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль администратора или системного администратора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [TypeOfLastEntryFM](Properties#group___properties_1ga17c9da66f4d43c074e436b9226365237) - признак типа последней записи, сделанной в ФП,

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - дата последней записи в ФП..

#### Returns
Код ошибки

#### `public int `[`GetRangeDatesAndSessions`](#group___old_1ga155d1568b0847c96d2f4a4e2b1bfa51b)`()` <a name="group___old_1ga155d1568b0847c96d2f4a4e2b1bfa51b"></a>

Получить диапазон дат и смен.

Запрос диапазонов дат и смен записей в ФП.

Работает в режимах 5 и 4. Переводит ККМ в режим 5 в случае неправильного пароля налогового инспектора.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль налогового инспектора.

Модифицируемые свойства:

* [FirstSessionDate](Properties#group___properties_1ga72e84737db283fbd9ccd3b39f92b1345) - дата стартовой смены фискального отчета,

* [LastSessionDate](Properties#group___properties_1ga0827c6858dc5645a6939c3a037b7ceba) - дата последней смены фискального отчета,

* [FirstSessionNumber](Properties#group___properties_1gaaf6a0033038909ddbef52c00ab5b1b2c) - номер стартовой смены, имеющейся в ФП и попавшей в запрашиваемый диапазон,

* [LastSessionNumber](Properties#group___properties_1ga6a55f42fec0fe611a871c8ec6629e0db) - номер завершающей смены, имеющейся в ФП и попавшей в запрашиваемый диапазон.

#### Returns
Код ошибки

#### `public int `[`InitFM`](#group___old_1ga8e667a66a81d9a8e463a43fad718addc)`()` <a name="group___old_1ga8e667a66a81d9a8e463a43fad718addc"></a>

Инициализировать ФП.

Команда инициализации фискальной памяти (ФП).

Команда доступна только в случае установки в ФП процессора с программным обеспечением для инициализации и используется в технологических целях при производстве ККМ на заводе-изготовителе. Метод выполняется только при наличии технологического процессора.

#### Returns
Код ошибки

#### `public int `[`InterruptDataStream`](#group___old_1ga389b74d603745cfd985c2d97223564e6)`()` <a name="group___old_1ga389b74d603745cfd985c2d97223564e6"></a>

Прервать выдачу данных.

Метод прерывает выдачу данных.

1. Переводит ККМ в режим, в котором она была до подачи команды DampRequest.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`InterruptFullReport`](#group___old_1ga552d8089056b8195812c5c6c6b8e62d6)`()` <a name="group___old_1ga552d8089056b8195812c5c6c6b8e62d6"></a>

Прервать полный отчёт.

Метод прерывает печать полного фискального отчета.

Работает в режиме 11. Метод восстанавливает режим работы ККМ, из которого был запущен полный отчет.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

#### Returns
Код ошибки

#### `public int `[`ReadFeatureLicenses`](#group___old_1ga14f05053d75331956915a4cd046e7c63)`()` <a name="group___old_1ga14f05053d75331956915a4cd046e7c63"></a>

Прочитать лицензию из ККМ.

Позволяет прочитать лицензию из ККМ.

Метод может вызываться в любом режиме. Не меняет режима ККМ.

Модифицируемые свойства:

* [License](Properties#group___properties_1gac91d0ac1f858504fb2eb207c076ed95b) - лицензия.

#### Returns
Код ошибки

#### `public int `[`ReadLicense`](#group___old_1ga7ff9ac1e449b278f8c79888b0b8e0e5b)`()` <a name="group___old_1ga7ff9ac1e449b278f8c79888b0b8e0e5b"></a>

Прочитать лицензию.

Команда чтения лицензии из ККМ.

Работает в любом режиме, кроме режима 1. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

Модифицируемые свойства:

* [License](Properties#group___properties_1gac91d0ac1f858504fb2eb207c076ed95b) - текстовый параметр, содержащий лицензию.

#### Returns
Код ошибки

#### `public int `[`SetSerialNumber`](#group___old_1gaeee108d4d216efc6bafdbfe7021d81e0)`()` <a name="group___old_1gaeee108d4d216efc6bafdbfe7021d81e0"></a>

Установить заводской номер.

Команда установки заводского номера ККМ стандартной для России длины в 8 символов.

Работает только в режиме 4. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль налогового инспектора,

* [SerialNumber](Properties#group___properties_1gaa32777d960697ab6c945a6501b1827fe) - текстовый параметр (строка), содержащий серийный номер ККМ.

#### Returns
Код ошибки

#### `public int `[`WriteFeatureLicenses`](#group___old_1gab0c71eb95f9b1a5625eaa8b52d879711)`()` <a name="group___old_1gab0c71eb95f9b1a5625eaa8b52d879711"></a>

Записать лицензию в ККМ.

Записывает лицензию в ККМ. Для этого передается лицензия и цифровая подпись.

Метод может вызываться в любом режиме. Не меняет режима ККМ.

Используемые свойства:

* [License](Properties#group___properties_1gac91d0ac1f858504fb2eb207c076ed95b) - лицензия,

* [DigitalSign](Properties#group___properties_1ga8de7cd22e91402260155f7fff1c936bb) - цифровая подпись лицензии.

#### Returns
Код ошибки

#### `public int `[`WriteLicense`](#group___old_1ga73ff138daa3ff998228b3f09fdf6bd21)`()` <a name="group___old_1ga73ff138daa3ff998228b3f09fdf6bd21"></a>

Записать лицензию.

Команда записи лицензии в ККМ.

Работает в любом режиме, кроме режима 1. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

* [License](Properties#group___properties_1gac91d0ac1f858504fb2eb207c076ed95b) - текстовый параметр, содержащий лицензию.

#### Returns
Код ошибки


## Общие методы работы с фискальными регистраторами(ФР): связь, состояние, модель, прогон, ДЯ, гудок, сброс

### Связь с ФР

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`Connect`](#group___common__ecr_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)`()`            | Установить связь
`public int `[`Disconnect`](#group___common__ecr_1ga11d8f7dc7749e3c5a2513621c1fc05e9)`()`            | Разорвать связь.
`public int `[`FindDevice`](#group___common__ecr_1gaa06a62761f511161753af61368c5a559)`()`            | Поиск устройства
`public int `[`SetExchangeParam`](#group___common__ecr_1gaf57274c262d3377f21bd68483c3425dc)`()`            | Установить Параметры Обмена.
`public int `[`GetExchangeParam`](#group___common__ecr_1ga4c68f1dbb2b2f6cb0e205497237bd520)`()`            | Получить параметры обмена.

### Состояние ФР
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`GetECRStatus`](#group___common__ecr_1ga31aa02120c0f37c11cb49a130f8cbccc)`()`            | Получить состояние ККМ.
`public int `[`GetShortECRStatus`](#group___common__ecr_1ga0ae84596264552b7ce95a10acecc8225)`()`            | Получить короткий запрос состояния ККМ.

### Модель ФР

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`GetDeviceMetrics`](#group___common__ecr_1ga2bd1f80e9edacb28abc8d5084437dc12)`()`            | Получить параметры устройства.
`public int `[`ReadModelParamDescription`](#group___common__ecr_1gadcab51c5aa0dd81a16d5ffb92cc8c712)`()`            | Прочитать описание параметра модели
`public int `[`ReadModelParamValue`](#group___common__ecr_1ga3c9fe3b111bb75f4122c6e3bef1fafda)`()`            | Прочитать параметр модели

### Тестовый прогон
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`Test`](#group___common__ecr_1ga3cb97243887804a7aa18772d26ad9a74)`()`            | Тестовый прогон.
`public int `[`InterruptTest`](#group___common__ecr_1ga7a21d8b0d62d76f3c01c944ff889d8ce)`()`            | Прервать тестовый прогон.

### Денежный ящик
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`OpenDrawer`](#group___common__ecr_1ga6154abb8ebc47e8ff5d0c0e29d81c7ef)`()`            | Открыть денежный ящик.
`public int `[`ReadCashDrawerSum`](#group___common__ecr_1ga13369fcd90de62401e06cc26ddd38b4a)`()`            | Получить сумму денег в денежном ящике

### Описание ошибки ФР
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`ClearResult`](#group___common__ecr_1ga0e08386e893416fc310e1e4fa7b763e3)`()`            | Очистить код ошибки
`public int `[`ReadErrorDescription`](#group___common__ecr_1gada470d1804bdd31e21318258c21837c9)`()`            | Получить описание ошибки
`public int `[`ReadLastErrorDescription`](#group___common__ecr_1ga6c8d98f2e798352e2c3530d368579902)`()`            | Получить описание последней ошибки

### Другие методы
 Members&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`Beep`](#group___common__ecr_1ga209f29394221e34ca507e69e697c2902)`()`            | Гудок.
`public int `[`ExchangeBytes`](#group___common__ecr_1ga3cc822739a36fc4ea2027dc435c44dcb)`()`            | Метод посылает последовательность байтов от хоста в ККТ и получает ответ.
`public int `[`OFDExchange`](#group___common__ecr_1ga748255929ae029c07e360d124d528197)`()`            | Выполнить единичный обмен с ОФД средствами драйвера(EoD)
`public int `[`RebootKKT`](#group___common__ecr_1ga0b2475ae9bed3cc67336b401a50aeb67)`()`            | Перезагрузить ККТ.
`public int `[`ResetECR`](#group___common__ecr_1ga6a03d7425c1b38a76f6f4e8626e779d9)`()`            | Сброс ККМ
`public int `[`WaitForPrinting`](#group___common__ecr_1ga932a7701315c342a59dd7c065a3a9dbc)`()`            | Ожидать завершения печати.

## Members

#### `public int `[`Beep`](#group___common__ecr_1ga209f29394221e34ca507e69e697c2902)`()` <a name="group___common__ecr_1ga209f29394221e34ca507e69e697c2902"></a>

Гудок.

Выдача звукового сигнала на ККМ.

Метод может вызываться в любом режиме. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`ClearResult`](#group___common__ecr_1ga0e08386e893416fc310e1e4fa7b763e3)`()` <a name="group___common__ecr_1ga0e08386e893416fc310e1e4fa7b763e3"></a>

Очистить код ошибки

Устанавливает значения свойств [ResultCode](Properties#group___properties_1gaa80cbc9da382cd9be76d05f400556cf5) и [ResultCodeDescription](Properties#group___properties_1ga21bb38376b6409821ac21acdc1e7a311) в 0 и "Ошибок нет"

#### Returns
Код ошибки

#### `public int `[`Connect`](#group___common__ecr_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)`()` <a name="group___common__ecr_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf"></a>

Установить связь

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [ComNumber](Properties#group___properties_1gaf4922492ad150779fd11ad90b7afaa4e) - номер Com-порта ПК к которому подсоединена ККМ (0 – порт 1),

* [BaudRate](Properties#group___properties_1ga7e4c828dee1575dd1499bb5965fd11fa) - скорость обмена между ККМ и подключенным к ней устройством,

* [Timeout](Properties#group___properties_1gaff72342cdd17b70e3492fea137e098a2) - таймаут приема байта,

* [ComputerName](Properties#group___properties_1ga6046eaa296c09da436f6dd209e379779) - имя компьютера, к которому подключена ККТ,

* [ProtocolType](Properties#group___properties_1ga08aea3e5990ace4e5f4209fc6c5ba9e1) - тип протокола,

* [ConnectionType](Properties#group___properties_1ga8fcf59a045332990a484287abcfc0ce2) -тип подключения,

* [TCPPort](Properties#group___properties_1ga166035cf8962a2b2f63580742cb94dd6) - TCP порт ККТ,

* [IPAddress](Properties#group___properties_1ga602f794dea1ade895214d1ab5dd50a2d) - IP адрес,

* [UseIPAddress](Properties#group___properties_1ga4f6e6c91a01d4ea7977c718222d278b3) - использовать при подключении IPAddress или ComputerName.

#### Returns
Код ошибки

#### `public int `[`Disconnect`](#group___common__ecr_1ga11d8f7dc7749e3c5a2513621c1fc05e9)`()` <a name="group___common__ecr_1ga11d8f7dc7749e3c5a2513621c1fc05e9"></a>

Разорвать связь.

Освобождает COM-порт ПК, занятый под драйвер методом Connect.

#### Returns
Код ошибки

#### `public int `[`ExchangeBytes`](#group___common__ecr_1ga3cc822739a36fc4ea2027dc435c44dcb)`()` <a name="group___common__ecr_1ga3cc822739a36fc4ea2027dc435c44dcb"></a>

Метод посылает последовательность байтов от хоста в ККТ и получает ответ.

Посылает последовательность по текущему транспортному слою

Метод может вызываться в любой момент времени

Используемые свойства:

* [TransferBytes](Properties#group___properties_1ga2544be7b682bacc0635b22e9d850db91) - Последовательность байтов, посылаемая от хоста в ККТ.

Модифицируемые свойства:

* [TransferBytes](Properties#group___properties_1ga2544be7b682bacc0635b22e9d850db91) - ответ ККТ

#### Returns
Код ошибки

#### `public int `[`FindDevice`](#group___common__ecr_1gaa06a62761f511161753af61368c5a559)`()` <a name="group___common__ecr_1gaa06a62761f511161753af61368c5a559"></a>

Поиск устройства

Ищет устройство в зависимости от свойства [ConnectionType](Properties#group___properties_1ga8fcf59a045332990a484287abcfc0ce2) если #TConnectionType::Tcp - слушает широковещательную рассылку от ККТ в сети. Иначе пытается установить соединение по протоколу ФР со всеми COM/tty портами в системе

Используемые свойства:

* [ConnectionType](Properties#group___properties_1ga8fcf59a045332990a484287abcfc0ce2)

Модифицируемые свойства:

* [ConnectionURI](Properties#group___properties_1ga3dedb31f84703128282da2dea9b5debb) - URI обнаруженного устройства

* [IPAddress](Properties#group___properties_1ga602f794dea1ade895214d1ab5dd50a2d) - IP адрес обнаруженного устройства

* [ComputerName](Properties#group___properties_1ga6046eaa296c09da436f6dd209e379779) - IP адрес обнаруженного устройства

* [TCPPort](Properties#group___properties_1ga166035cf8962a2b2f63580742cb94dd6) - TCP порт обнаруженного устройства

* [ComNumber](Properties#group___properties_1gaf4922492ad150779fd11ad90b7afaa4e) - индекс COM порта в системе

* [BaudRate](Properties#group___properties_1ga7e4c828dee1575dd1499bb5965fd11fa) - скорость соединения по COM

#### `public int `[`GetDeviceMetrics`](#group___common__ecr_1ga2bd1f80e9edacb28abc8d5084437dc12)`()` <a name="group___common__ecr_1ga2bd1f80e9edacb28abc8d5084437dc12"></a>

Получить параметры устройства.

Запрашивает технические параметры устройства.

Метод может вызываться в любом режиме. Не меняет режима ККМ.

Модифицируемые свойства:

* [UMajorProtocolVersion](Properties#group___properties_1gadf85fa929a78d9a159581ede8d44410c) - версия протокола связи с ПК, используемая устройством,

* [UMinorProtocolVersion](Properties#group___properties_1ga3c466baf35a25fe4ae39e09863598263) - подверсия протокола связи с ПК, используемая устройством,

* [UMajorType](Properties#group___properties_1ga1a25392080f3d6898d7a8f003c2b8954) - тип запрашиваемого устройства,

* [UMinorType](Properties#group___properties_1ga7d0cfe2ce2667717908baeddccb08c09) - подтип запрашиваемого устройства,

* [UModel](Properties#group___properties_1ga62703cf9187afe6acfdbc2e90c97d185) - модель запрашиваемого устройства,

* [UCodePage](Properties#group___properties_1gafdb1c7155b329a55fc5d748d21fb8c69) - кодовая страница, используемая устройством,

* [UDescription](Properties#group___properties_1ga24f47dd70f42fa150d3c86b7e5e563a8) - название устройства,

* [CapGetShortECRStatus](Properties#group___properties_1gaf5fe8306f1bdc536b19fbf8e77dd2689) - команда GetShortECRStatus поддерживается.

#### Returns
Код ошибки

#### `public int `[`GetECRStatus`](#group___common__ecr_1ga31aa02120c0f37c11cb49a130f8cbccc)`()` <a name="group___common__ecr_1ga31aa02120c0f37c11cb49a130f8cbccc"></a>

Получить состояние ККМ.

Метод запрашивает состояние ККМ.

Метод может вызываться в любом режиме, кроме режима 1. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [ECRSoftVersion](Properties#group___properties_1gaf3f5e419754f0cfd62356858cedb8fdd) - версия внутреннего программного обеспечения ККМ,

* [ECRBuild](Properties#group___properties_1ga99e625264f8e5635c85729e3c8ddbf21) - номер сборки ПО ККМ,

* [ECRSoftDate](Properties#group___properties_1ga119909c2ac02f50778e91f05f2e65da6) - дата внутреннего программного обеспечения ККМ,

* [LogicalNumber](Properties#group___properties_1gac50764c5755aa43bfd580923ed467676) - логический номер ККМ в торговом зале,

* [OpenDocumentNumber](Properties#group___properties_1ga082b090db914cc21878bc6b4fa5f429a) - сквозной номер последнего документа ККМ,

* [ECRFlags](Properties#group___properties_1gae257f21d2b3aa04fc3c4933356c0a06d) - флаги ККМ,

* [ReceiptRibbonIsPresent](Properties#group___properties_1ga1049c26016c17173e49cd96ffa175418) - рулон чековой ленты есть,

* [JournalRibbonIsPresent](Properties#group___properties_1gaff74dbdff4aa2bb8c4d8b09304f1c5de) - рулон операционного журнала есть,

* [SKNOStatus](Properties#group___properties_1ga2ee36a0c5ea7bdc08ec9227bfded5964) - последний статус СКНО (Для белорусских ККТ),

* [SlipDocumentIsPresent](Properties#group___properties_1ga64edbded5f00be83bcb2df674966ad4d) - подкладной документ есть,

* [SlipDocumentIsMoving](Properties#group___properties_1ga3bc36beefe338b84037d611151520c58) - подкладной документ проходит под датчиком,

* [PointPosition](Properties#group___properties_1gad35ce9a101ce8cabc9054214d8b7ca54) - признак положения десятичной точки,

* [EKLZIsPresent](Properties#group___properties_1ga1e89a55941f34ac8e05dbbae2c1990d9) - ЭКЛЗ есть,

* [JournalRibbonOpticalSensor](Properties#group___properties_1gafaa185f720ddeebb06b3b7a9eb759090) - лента операционного журнала проходит под оптическим датчиком,

* [ReceiptRibbonOpticalSensor](Properties#group___properties_1gaa2f3c364e88edc530831a57127aa26bf) – чековая лента проходит под оптическим датчиком,

* [JournalRibbonLever](Properties#group___properties_1ga2e8b5bd876fd4754bb1b4dd6051872f7) - рычаг термоголовки операционного журнала опущен,

* [ReceiptRibbonLever](Properties#group___properties_1gaca0f56870b04ec1d07c17bec2ebefaec) - рычаг термоголовки чековой ленты опущен,

* [LidPositionSensor](Properties#group___properties_1ga51bd1861090b0ecfff029e0038d0e544) – крышка корпуса не установлена,

* [IsPrinterLeftSensorFailure](Properties#group___properties_1ga44df969fd301a1fb54da3a8201c62b5a) – отказ левого датчика печатающего механизма,

* [IsPrinterRightSensorFailure](Properties#group___properties_1gaa2db88a07f2a924e56537180d7a928f2) – отказ правого датчика печатающего механизма,

* [PresenterIn](Properties#group___properties_1ga217de8834e31d4a651f97006e0e61481) – на входе накопителя есть бумага,

* [PresenterOut](Properties#group___properties_1ga21ad950d2ade6135462f68403c91cc87) – на выходе накопителя есть бумага,

* [IsDrawerOpen](Properties#group___properties_1ga29b96e6485d097cf49bf1a09c2d67816) – денежный ящик открыт,

* [IsEKLZOverflow](Properties#group___properties_1gac6f00807c1765d454afef247268219de) – ЭКЛЗ близка к переполнению,

* [QuantityPointPosition](Properties#group___properties_1ga8c4ec802038c1c3f6736029e0528a4ab) - 3 знака после запятой,

* [ECRMode](Properties#group___properties_1ga0f80872fbeb283d084a49f389865a98e) - режим ККМ,

* [ECRModeDescription](Properties#group___properties_1gaefbe4cd3b875c58e2982de54924346aa) - описание режима ККМ,

* [ECRMode8Status](Properties#group___properties_1ga70a3383d7c63181fb9e91029fdf60409) - одно из состояний, когда ККМ находится в режиме 8,

* [ECRModeStatus](Properties#group___properties_1gaf1b7ecb28d5d6b089af38e456df944e9) - одно из состояний, когда ККМ находится в режимах 13 и 14,

* [ECRAdvancedMode](Properties#group___properties_1ga9260d083cef522c0fdf65497048473ff) подрежим ККМ,

* [ECRAdvancedModeDescription](Properties#group___properties_1ga17875ec96538b23f04dcfeca47883b92) - описание подрежима ККМ,

* [PortNumber](Properties#group___properties_1ga9ae86a3514cba0e464401a23bea14be8) - порт ККМ, через который она подключена к ПК,

* [FMSoftVersion](Properties#group___properties_1ga66dbd8aebd4b9e25729106e9fdde6e41) - версия внутреннего программного обеспечения ФП ККМ,

* [FMBuild](Properties#group___properties_1ga519684e7b11b3651f41306ab15a15182) - номер сборки ПО ФП ККМ,

* [FMSoftDate](Properties#group___properties_1ga311a2f6b050af597b31162679edd076d) - дата внутреннего программного обеспечения ККМ,

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - внутренняя дата ККМ,

* [Time](Properties#group___properties_1gab79182d92947d482f5416b0869d8ca96) - внутреннее время ККМ,

* [TimeStr](Properties#group___properties_1gaf1b548156a331805cb75ad375a9c01ef) - строковое представление свойства Time

* [FMFlags](Properties#group___properties_1gaaf74416322daf9f53b3a638c48756358) - флаги ФП ККМ,

* [FM1IsPresent](Properties#group___properties_1ga0239af188b634d2836ddbdf1e569238d) – ФП1 есть,

* [FM2IsPresent](Properties#group___properties_1ga70bec8adfda42e498a4c0618930d6f54) – ФП2 есть,

* [LicenseIsPresent](Properties#group___properties_1ga3b3faeb91c69362caa1e2a639767af4b) – лицензия введена,

* [FMOverflow](Properties#group___properties_1ga666512055f658d695f1011a612ad1ed2) – переполнение ФП,

* [IsBatteryLow](Properties#group___properties_1ga4fd0b50eaff821a521ce2be9bb6c296a) – напряжение на батарее пониженное,

* [IsLastFMRecordCorrupted](Properties#group___properties_1gabb0930fccf6080f105be132b7440183e) – последняя запись в ФП испорчена,

* [IsFMSessionOpen](Properties#group___properties_1ga051332d00aed8ac0ed056dd59da313ea) – смена в ФП открыта,

* [IsFM24HoursOver](Properties#group___properties_1ga3c936a6db02dec62493c2f92df3beb2c) – 24 часа в ФП истекли,

* [SerialNumber](Properties#group___properties_1gaa32777d960697ab6c945a6501b1827fe) - серийный номер ККМ,

* [SessionNumber](Properties#group___properties_1gaf553f965df1812894895877cb4d43da0) - номер последней закрытой на ККМ смены,

* [FreeRecordInFM](Properties#group___properties_1ga643ec6da2277ff7ecbb80a8dfc9037d4) - количество свободных записей в ФП,

* [RegistrationNumber](Properties#group___properties_1gad883d00ab08f0c16eabfbb842524a7d6) - количество перерегистраций(фискализаций), проведенных на ККМ,

* [FreeRegistration](Properties#group___properties_1ga874f4db4e827ed2dc7f5f810a910ce31) - количество оставшихся перерегистраций(фискализаций), которые можно произвести на ККМ,

* [INN](Properties#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) - идентификационный номер налогоплательщика.

#### Returns
Код ошибки

#### `public int `[`GetExchangeParam`](#group___common__ecr_1ga4c68f1dbb2b2f6cb0e205497237bd520)`()` <a name="group___common__ecr_1ga4c68f1dbb2b2f6cb0e205497237bd520"></a>

Получить параметры обмена.

Метод запрашивает параметры порта ККМ (скорость обмена, таймаут приёма байта).

Метод может вызываться в любом режиме.Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль для исполнения метода драйвера,

* [PortNumber](Properties#group___properties_1ga9ae86a3514cba0e464401a23bea14be8) - порт ККМ, через который она подключена к ПК.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

* [BaudRate](Properties#group___properties_1ga7e4c828dee1575dd1499bb5965fd11fa) - cкорость обмена между ККМ и подключенным к ней устройством (соответствие между кодом скорости и её значением смотри в описании свойства),

* [Timeout](Properties#group___properties_1gaff72342cdd17b70e3492fea137e098a2) - тайм-аут приема байта.

#### Returns
Код ошибки

#### `public int `[`GetShortECRStatus`](#group___common__ecr_1ga0ae84596264552b7ce95a10acecc8225)`()` <a name="group___common__ecr_1ga0ae84596264552b7ce95a10acecc8225"></a>

Получить короткий запрос состояния ККМ.

Метод запрашивает состояние ККМ.

Метод может вызываться в любом режиме, кроме режима 1. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [ECRFlags](Properties#group___properties_1gae257f21d2b3aa04fc3c4933356c0a06d) флаги ККМ,

* [ReceiptRibbonIsPresent](Properties#group___properties_1ga1049c26016c17173e49cd96ffa175418) - рулон чековой ленты есть,

* [JournalRibbonIsPresent](Properties#group___properties_1gaff74dbdff4aa2bb8c4d8b09304f1c5de) - рулон операционного журнала есть,

* [SKNOStatus](Properties#group___properties_1ga2ee36a0c5ea7bdc08ec9227bfded5964) - последний статус СКНО (Для белорусских ККТ),

* [SlipDocumentIsPresent](Properties#group___properties_1ga64edbded5f00be83bcb2df674966ad4d) - подкладной документ есть,

* [SlipDocumentIsMoving](Properties#group___properties_1ga3bc36beefe338b84037d611151520c58) - подкладной документ проходит под датчиком,

* [PointPosition](Properties#group___properties_1gad35ce9a101ce8cabc9054214d8b7ca54) - признак положения десятичной точки,

* [EKLZIsPresent](Properties#group___properties_1ga1e89a55941f34ac8e05dbbae2c1990d9) - ЭКЛЗ есть,

* [JournalRibbonOpticalSensor](Properties#group___properties_1gafaa185f720ddeebb06b3b7a9eb759090) - лента операционного журнала проходит под оптическим датчиком,

* [ReceiptRibbonOpticalSensor](Properties#group___properties_1gaa2f3c364e88edc530831a57127aa26bf) – чековая лента проходит под оптическим датчиком,

* [JournalRibbonLever](Properties#group___properties_1ga2e8b5bd876fd4754bb1b4dd6051872f7) - рычаг термоголовки операционного журнала опущен,

* [ReceiptRibbonLever](Properties#group___properties_1gaca0f56870b04ec1d07c17bec2ebefaec) - рычаг термоголовки чековой ленты опущен,

* [LidPositionSensor](Properties#group___properties_1ga51bd1861090b0ecfff029e0038d0e544) – крышка корпуса не установлена,

* [IsPrinterLeftSensorFailure](Properties#group___properties_1ga44df969fd301a1fb54da3a8201c62b5a) – отказ левого датчика печатающего механизма,

* [IsPrinterRightSensorFailure](Properties#group___properties_1gaa2db88a07f2a924e56537180d7a928f2) – отказ правого датчика печатающего механизма,

* [PresenterIn](Properties#group___properties_1ga217de8834e31d4a651f97006e0e61481) – на входе накопителя есть бумага,

* [PresenterOut](Properties#group___properties_1ga21ad950d2ade6135462f68403c91cc87) – на выходе накопителя есть бумага,

* [IsDrawerOpen](Properties#group___properties_1ga29b96e6485d097cf49bf1a09c2d67816) – денежный ящик открыт,

* [IsEKLZOverflow](Properties#group___properties_1gac6f00807c1765d454afef247268219de) – ЭКЛЗ близка к переполнению,

* [QuantityPointPosition](Properties#group___properties_1ga8c4ec802038c1c3f6736029e0528a4ab) - 3 знака после запятой,

* [ECRMode](Properties#group___properties_1ga0f80872fbeb283d084a49f389865a98e) - режим ККМ,

* [ECRModeDescription](Properties#group___properties_1gaefbe4cd3b875c58e2982de54924346aa) - описание режима ККМ,

* [ECRMode8Status](Properties#group___properties_1ga70a3383d7c63181fb9e91029fdf60409) - одно из состояний, когда ККМ находится в режиме 8,

* [ECRModeStatus](Properties#group___properties_1gaf1b7ecb28d5d6b089af38e456df944e9) - одно из состояний, когда ККМ находится в режимах 13 и 14,

* [ECRAdvancedMode](Properties#group___properties_1ga9260d083cef522c0fdf65497048473ff) - подрежим ККМ,

* [ECRAdvancedModeDescription](Properties#group___properties_1ga17875ec96538b23f04dcfeca47883b92) - описание подрежима ККМ,

* [QuantityOfOperations](Properties#group___properties_1gaa28f4dc55a04baf0a2a75fe480b9b134) - количество выполненных операций регистрации в чеке,

* [BatteryVoltage](Properties#group___properties_1ga7a1c48d39f588a82726c30f5d186a954) - напряжение резервной батареи,

* [PowerSourceVoltage](Properties#group___properties_1gad3c3d9f843fe03bacd59d5ee9381f2be) - напряжение источника питания,

* [FMResultCode](Properties#group___properties_1ga9e9f1763bd130be5b6a2467c255ac3ce) - код ошибки ФП,

* [EKLZResultCode](Properties#group___properties_1ga27d0169261e3e22cf81dda5233645c4b) - код ошибки ЭКЛЗ.

#### Returns
Код ошибки

#### `public int `[`InterruptTest`](#group___common__ecr_1ga7a21d8b0d62d76f3c01c944ff889d8ce)`()` <a name="group___common__ecr_1ga7a21d8b0d62d76f3c01c944ff889d8ce"></a>

Прервать тестовый прогон.

Прерывает тестовый прогон ККМ.

10. Переводит ККМ в режим, в котором она была до подачи команды Test.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`OFDExchange`](#group___common__ecr_1ga748255929ae029c07e360d124d528197)`()` <a name="group___common__ecr_1ga748255929ae029c07e360d124d528197"></a>

Выполнить единичный обмен с ОФД средствами драйвера(EoD)

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [OFDServer](Properties#group___properties_1ga165a1630151648125e00824c63c0dee5) - сервер ОФД

* [OFDPort](Properties#group___properties_1ga98a0ffdc090ba0ab280b91fe617e8fb8) - порт сервера ОФД

* [Timeout](Properties#group___properties_1gaff72342cdd17b70e3492fea137e098a2) - таймаут обмена с ОФД в миллисекундах

#### Returns
Код ошибки

#### `public int `[`OpenDrawer`](#group___common__ecr_1ga6154abb8ebc47e8ff5d0c0e29d81c7ef)`()` <a name="group___common__ecr_1ga6154abb8ebc47e8ff5d0c0e29d81c7ef"></a>

Открыть денежный ящик.

Команда открывает обозначенный денежный ящик.

Любой. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [DrawerNumber](Properties#group___properties_1ga60505541a005fef9ad90538f7518fbf0) - номер денежного ящика.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`ReadCashDrawerSum`](#group___common__ecr_1ga13369fcd90de62401e06cc26ddd38b4a)`()` <a name="group___common__ecr_1ga13369fcd90de62401e06cc26ddd38b4a"></a>

Получить сумму денег в денежном ящике

Позволяет получить сумму денег в денежном ящике

Метод может вызываться в любом режиме. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль пользователя.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - сумма денег в денежном ящике.

#### Returns
Код ошибки

#### `public int `[`ReadErrorDescription`](#group___common__ecr_1gada470d1804bdd31e21318258c21837c9)`()` <a name="group___common__ecr_1gada470d1804bdd31e21318258c21837c9"></a>

Получить описание ошибки

Используемые свойства:

* [ErrorCode](Properties#group___properties_1ga5ff36a24ca4cf258b1a3a7648fe28122) - код ошибки

Модифицируемые свойства:

* [ErrorDescription](Properties#group___properties_1gae91f853b77baf093a8ebdfa0b4f9e88c) - текстовое описание ошибки

#### Returns
Код ошибки

#### `public int `[`ReadLastErrorDescription`](#group___common__ecr_1ga6c8d98f2e798352e2c3530d368579902)`()` <a name="group___common__ecr_1ga6c8d98f2e798352e2c3530d368579902"></a>

Получить описание последней ошибки

Модифицируемые свойства:

* [ErrorDescription](Properties#group___properties_1gae91f853b77baf093a8ebdfa0b4f9e88c) - текстовое описание ошибки

Поддерживается не всеми моделями

#### Returns
Код ошибки

#### `public int `[`ReadModelParamDescription`](#group___common__ecr_1gadcab51c5aa0dd81a16d5ffb92cc8c712)`()` <a name="group___common__ecr_1gadcab51c5aa0dd81a16d5ffb92cc8c712"></a>

Прочитать описание параметра модели

Используемые свойства:

* [ModelParamNumber](Properties#group___properties_1ga124f79ea58fdb420bc4a1437f9b9efbe) - Номер параметра модели.

Модифицируемые свойства:

* [ModelParamDescription](Properties#group___properties_1ga93efd257f5ccd5efc180114306abdd86) - Описание параметра модели.

#### Returns
Код ошибки

#### `public int `[`ReadModelParamValue`](#group___common__ecr_1ga3c9fe3b111bb75f4122c6e3bef1fafda)`()` <a name="group___common__ecr_1ga3c9fe3b111bb75f4122c6e3bef1fafda"></a>

Прочитать параметр модели.

Метод записывает значение параметра [ModelParamNumber](Properties#group___properties_1ga124f79ea58fdb420bc4a1437f9b9efbe) модели ККТ в свойство [ModelParamValue](Properties#group___properties_1ga6f731a277019bd7407d1a3d64946f2b1).

Используемые свойства:

* [ModelParamNumber](Properties#group___properties_1ga124f79ea58fdb420bc4a1437f9b9efbe) - Номер параметра модели.

Модифицируемые свойства:

* [ModelParamValue](Properties#group___properties_1ga6f731a277019bd7407d1a3d64946f2b1) - Значение параметра модели.

#### Returns
Код ошибки

#### `public int `[`RebootKKT`](#group___common__ecr_1ga0b2475ae9bed3cc67336b401a50aeb67)`()` <a name="group___common__ecr_1ga0b2475ae9bed3cc67336b401a50aeb67"></a>

Перезагрузить ККТ.

Перезагружает ККТ

#### Returns
Код ошибки

#### `public int `[`ResetECR`](#group___common__ecr_1ga6a03d7425c1b38a76f6f4e8626e779d9)`()` <a name="group___common__ecr_1ga6a03d7425c1b38a76f6f4e8626e779d9"></a>

Сброс ККМ.

Метод выполняет следующую последовательность действий

* Выполняет команду ожидания печати ([WaitForPrinting](#group___common__ecr_1ga932a7701315c342a59dd7c065a3a9dbc)).

* Запрашивает состояние ККТ и анализирует режим ККТ. Далее приведены значения режимов и действия программы:

Режим  |Действие  |Название команды
--------- | --------- | ---------
1 (Выдача данных)  |Прерывает выдачу данных  |[InterruptDataStream](Methods_old#group___old_1ga389b74d603745cfd985c2d97223564e6)
6 (Ожидание подтверждения вводе даты)  |Подтверждает дату  |[ConfirmDate](Methods_programming#group___programming_1ga8bd2df0f81dea3ff16235b171bd3f31d)
8 (Открытый документ)  |Отменяет чек  |[CancelCheck](Methods_receipt#group___receipt_1gaae87ee5687c54e26fde7a2ba1dc8525f)
10 (Тестовый прогон)  |Прерывает тестовый прогон  |[InterruptTest](#group___common__ecr_1ga7a21d8b0d62d76f3c01c944ff889d8ce)
11, 12, 14  |Ничего не делает  |
Другие значения режима ККТ  |Выход из метода  |

* В случае возникновения ошибки возвращает значение -35. Устанавливает значения свойств: [ResultCode](Properties#group___properties_1gaa80cbc9da382cd9be76d05f400556cf5) = -35, [ResultCodeDescription](Properties#group___properties_1ga21bb38376b6409821ac21acdc1e7a311) = «Не удалось сбросить ККМ».

* Если цикл повторился менее или равно 10 раз, возвращается к пункту 1)

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

#### Returns
Код ошибки

#### `public int `[`SetExchangeParam`](#group___common__ecr_1gaf57274c262d3377f21bd68483c3425dc)`()` <a name="group___common__ecr_1gaf57274c262d3377f21bd68483c3425dc"></a>

Установить Параметры Обмена.

Метод устанавливает новые параметры связи ККМ с ПК.

Метод может вызываться в любом режиме.Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль для исполнения метода драйвера,

* [PortNumber](Properties#group___properties_1ga9ae86a3514cba0e464401a23bea14be8) - порт ККМ, через который она подключена к ПК,

* [BaudRate](Properties#group___properties_1ga7e4c828dee1575dd1499bb5965fd11fa) - cкорость обмена между ККМ и подключенным к ней устройством (соответствие между кодом скорости и её значением смотри в описании свойства),

* [Timeout](Properties#group___properties_1gaff72342cdd17b70e3492fea137e098a2) - тайм-аут приема байта.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`Test`](#group___common__ecr_1ga3cb97243887804a7aa18772d26ad9a74)`()` <a name="group___common__ecr_1ga3cb97243887804a7aa18772d26ad9a74"></a>

Тестовый прогон.

Эта команда запускает тестовый прогон ККМ, т.е. печать тестового чека через определенные промежутки времени. Прерывается тестовый прогон ККМ только командой [InterruptTest](#group___common__ecr_1ga7a21d8b0d62d76f3c01c944ff889d8ce).

Работает в режимах 2, 3, 4, 7, 9 и 16. Переводит ККМ или принтер в режим 10 (возврат в прежний режим – вызов метода [InterruptTest](#group___common__ecr_1ga7a21d8b0d62d76f3c01c944ff889d8ce)).

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [RunningPeriod](Properties#group___properties_1ga21196e28b3afa8b140f19af1156120d1) - период вывода тестового чека в минутах в режиме тестового прогона.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`WaitForPrinting`](#group___common__ecr_1ga932a7701315c342a59dd7c065a3a9dbc)`()` <a name="group___common__ecr_1ga932a7701315c342a59dd7c065a3a9dbc"></a>

Ожидать завершения печати.

Метод запрашивает состояние ККТ и анализирует подрежим ККТ. В случае отсутствия связи запрос состояния повторяется до истечения времени, заданного в свойстве [ConnectionTimeout](Properties#group___properties_1ga6d5e4cd604542e3919fbb72c5d5d12b7). Далее приведены значения подрежимов и действия программы:

Подрежим  |Действие
--------- | ---------
0 - Бумага есть.  |Выход из метода.
1 - Пассивное отсутствие бумаги.  |Выдает ошибку -34: "Нет бумаги"
2 - Активное отсутствие бумаги.  |Выдает ошибку -34: "Нет бумаги"
3 - После активного отсутствия бумаги.  |ККТ ждет команду продолжения печати.Подает команду продолжения печати и возвращается в цикл.
4 - Фаза печати операции полных фискальных отчетов.  |Выполняет задержку, указанную в свойстве [WaitForPrintingDelay](Properties#group___properties_1gae78871457f286240fde576cd9be0602a) и возвращается в цикл.
5 - Фаза печати операции.  |Выполняет задержку, указанную в свойстве [WaitForPrintingDelay](Properties#group___properties_1gae78871457f286240fde576cd9be0602a) и возвращается в цикл.
Другие значения подрежима ФР  |Выход из метода.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [WaitForPrintingDelay](Properties#group___properties_1gae78871457f286240fde576cd9be0602a) - задержка ожидания печати,

* [ConnectionTimeout](Properties#group___properties_1ga6d5e4cd604542e3919fbb72c5d5d12b7) - таймаут подключения.

#### Returns
Код ошибки


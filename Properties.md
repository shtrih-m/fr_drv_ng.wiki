Свойства класса [`classic_interface`](#classclassic__interface) 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`bool `[`AutoEoD`](#group___properties_1gae17ff90b0d20fbdac4f125047c20744d) | Автоматичесий обмен с ОФД средствами драйвера
`std::string `[`BarCode`](#group___properties_1ga4b92dbeea0587cfc982db96e7a1dab3a) | Штрих-код, печатаемый на чеке
[`TBarcodeAlignment`](#classclassic__interface_1aea44d022b388983319024d29f2b5db21)` `[`BarcodeAlignment`](#group___properties_1gaa856db022cefb02162c91ba32804fe63) | Выравнивание штрих-кода
`int `[`BarcodeDataLength`](#group___properties_1gad9682d5c5819f7aff03e055873e6db48) | Длина данных штрих-кода
`std::string `[`BarcodeHex`](#group___properties_1gad263ba2d96725b0dfee632ae47022fb8) | Строка с двоичными данными штрих-кода
`int `[`BarcodeParameter1`](#group___properties_1gad22bb8addd2009d32a7c0e634a87bdc9) | Параметр штрих-кода 1.
`int `[`BarcodeParameter2`](#group___properties_1ga3f41517cc7af9d527ca263ed686c2671) | Параметр штрих-кода 2.
`int `[`BarcodeParameter3`](#group___properties_1ga9bf642228f289326d3c9a524876b4b7b) | Параметр штрих-кода 3.
`int `[`BarcodeParameter4`](#group___properties_1ga9ad6225ae554c470a8b663c450b89527) | Параметр штрих-кода 4.
`int `[`BarcodeParameter5`](#group___properties_1ga273087d96bff363719e6553794b81b52) | Параметр штрих-кода 5.
`int `[`BarcodeStartBlockNumber`](#group___properties_1gafa9e3d69d6f11d9872fb8ea9e2ed20a5) | Номер начального блока данных
`int `[`BarcodeType`](#group___properties_1gaf910ba9077524c95e29fc7a5c2e66e6b) | Тип штрих-кода
`int `[`BarWidth`](#group___properties_1ga5ac91eeb16ee2b4d1dbf05d2a17a193b) | Ширина вертикальной линии в штрих-коде
`double `[`BatteryVoltage`](#group___properties_1ga7a1c48d39f588a82726c30f5d186a954) | Напряжение на батарейке
`int `[`BaudRate`](#group___properties_1ga7e4c828dee1575dd1499bb5965fd11fa) | Скорость обмена.
`std::vector< uint8_t > `[`BlockData`](#group___properties_1gafcbf4dd6dd67abe7ea7666a64a6cac00) | Блок данных для загрузки
`std::string `[`BlockDataHex`](#group___properties_1ga19bf75fed4b9ad0d6ddc4235d64416e4) | Блок данных для загрузки, в виде HEX строки
`int `[`BlockNumber`](#group___properties_1ga76d4dacae9956518c656467fd28ca820) | Номер блока
`int `[`BlockType`](#group___properties_1ga0c12d5550a8d81180bcb43fa4b14093e) | Тип блока
`int `[`CalculationSign`](#group___properties_1gade588e032ba5ae65c0cb21420f129eb6) | Признак расчета
`bool `[`CapGetShortECRStatus`](#group___properties_1gaf5fe8306f1bdc536b19fbf8e77dd2689) | Поддерживается короткий запрос состояния.
`bool `[`CarryStrings`](#group___properties_1ga0071462d26326a00cb3ddc0721971aa7) | Переносить строки при печати
`bool `[`CenterImage`](#group___properties_1ga9de6fb1ff0d1d153c45c79118fc9f71b) | Центрировать картинку
`int64_t `[`Change`](#group___properties_1ga26a131727825b870ea7565e8c4b7c202) | Сдача
`int `[`CharHeight`](#group___properties_1ga6c185a72fe9bc2d870c460b8422b3868) | Высота символа
`int `[`CharWidth`](#group___properties_1ga4e6d15d56faa0c35b8407a403ef673f8) | Ширина символа
`int `[`CheckType`](#group___properties_1ga8c8729c0e051e112febacd4f7f9ee91d) | Тип чека
`int `[`ComNumber`](#group___properties_1gaf4922492ad150779fd11ad90b7afaa4e) | Номер Com-порта
`std::string `[`ComputerName`](#group___properties_1ga6046eaa296c09da436f6dd209e379779) | Имя компьютера
`bool `[`Connected`](#group___properties_1gae1ffa191751e6b146f8577a181c90db6) | Прочитать/Установить состояние соединения
`int `[`ConnectionTimeout`](#group___properties_1ga6d5e4cd604542e3919fbb72c5d5d12b7) | Таймаут подключения.
[`TConnectionType`](#classclassic__interface_1afb1ceaa017836b6d4e0afaabc7c4e231) [`ConnectionType`](#group___properties_1ga8fcf59a045332990a484287abcfc0ce2) | Тип подключения к устройству
`std::string `[`ConnectionURI`](#group___properties_1ga3dedb31f84703128282da2dea9b5debb) | URI для соединения с ККТ
`int64_t `[`ContentsOfCashRegister`](#group___properties_1ga4bf37ba40391ce0f28b91e1f7cc98e2b) | Содержимое денежного регистра
`int `[`ContentsOfOperationRegister`](#group___properties_1ga170b83665f39454e55b293a67dd286bf) | Содержимое операционного регистра
`int `[`CorrectionType`](#group___properties_1gad1b31d0c95b9d0b5d0d3a95b926f3ced) | Тип коррекции
`std::string `[`CustomerEmail`](#group___properties_1gafe45016c6cf01291471bcc9397ac957f) | EmailПользователя
`bool `[`CutType`](#group___properties_1ga9e0468f9acab4e8b26833c1fdf1e856c) | Тип отрезки
`std::string `[`DataBlock`](#group___properties_1ga7913507dc093d5bb1d82d49947f89387) | Блок данных
`int `[`DataBlockNumber`](#group___properties_1gacc89be6ef19ff11f31fff204cb2509f9) | Номер блока данных
`int `[`DataLength`](#group___properties_1ga4c03c2fe55abd4add6e08a32124620ce) | Длина данных
`std::time_t `[`Date`](#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) | Внутренняя дата ККМ
`std::time_t `[`Date2`](#group___properties_1ga7b6e8b75b8e4dc66cfdd77f2a128f1a1) | Дата2.
`bool `[`DelayedPrint`](#group___properties_1gab17493ec9f1255323f90696b3ef83a79) | Отложенная печать
`int `[`Department`](#group___properties_1ga25e8f3455a02458e60cbd624000c751b) | Номер отдела (секции)
`int `[`DeviceCode`](#group___properties_1gad7c51d2b274bf1494a0d60720ac94d10) | Код устройства
`std::string `[`DeviceCodeDescription`](#group___properties_1gac11c8c2af183bd1fc41730ce208a908a) | Описание устройства
`int `[`DeviceFunctionNumber`](#group___properties_1ga4463bf93339a1df07a4c3d096071151d) | Номер функции устройства
`std::string `[`DigitalSign`](#group___properties_1ga8de7cd22e91402260155f7fff1c936bb) | Цифровая подпись лицензии
`double `[`DiscountOnCheck`](#group___properties_1ga72dd817a0379223b6386aab0a6f31154) | Скидка на чек
`int `[`DocumentCount`](#group___properties_1gaf0473f99633d93f45b98a0ea09440ac5) | Количество документов
`std::string `[`DocumentName`](#group___properties_1ga23255d12354d740aa5950ae7c319ccaf) | Наименование документа
`uint32_t `[`DocumentNumber`](#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) | Номер документа
`int `[`DocumentType`](#group___properties_1gaac0bfa8c1cdea3a5e9d44e58793663f8) | Тип документа ФН
`int `[`DrawerNumber`](#group___properties_1ga60505541a005fef9ad90538f7518fbf0) | Номер денежного ящика
`uint32_t `[`DriverBuild`](#group___properties_1ga366d41d32ab633cfce9647f20fae4329) | Номер сборки драйвера
`uint32_t `[`DriverMajorVersion`](#group___properties_1ga3c4f9b1de78faac33085d5f8c4b0474d) | Номер версии драйвера
`uint32_t `[`DriverMinorVersion`](#group___properties_1ga717cd7238f161106cf646cce3edbc2ad) | Номер подверсии драйвера
`uint32_t `[`DriverRelease`](#group___properties_1ga717ba5bca4329ef4aa650f65d55b7025) | Номер релиза драйвера
`std::string `[`DriverVersion`](#group___properties_1ga783a5ab5a8ab2677de7b6e8e3a1c0bdf) | Версия драйвера
`int `[`ECRAdvancedMode`](#group___properties_1ga9260d083cef522c0fdf65497048473ff) | Подрежим ККМ
`std::string `[`ECRAdvancedModeDescription`](#group___properties_1ga17875ec96538b23f04dcfeca47883b92) | Описание подрежима ККМ
`int `[`ECRBuild`](#group___properties_1ga99e625264f8e5635c85729e3c8ddbf21) | Номер сборки ПО ККМ
`int `[`ECRFlags`](#group___properties_1gae257f21d2b3aa04fc3c4933356c0a06d) | Флаги ККМ
`int `[`ECRMode`](#group___properties_1ga0f80872fbeb283d084a49f389865a98e) | Режим ККМ
`int `[`ECRMode8Status`](#group___properties_1ga70a3383d7c63181fb9e91029fdf60409) | Статус 8 режима
`std::string `[`ECRModeDescription`](#group___properties_1gaefbe4cd3b875c58e2982de54924346aa) | Описание режима ККМ
`int `[`ECRModeStatus`](#group___properties_1gaf1b7ecb28d5d6b089af38e456df944e9) | Статус режима
`std::time_t `[`ECRSoftDate`](#group___properties_1ga119909c2ac02f50778e91f05f2e65da6) | Дата ПО ККМ
`std::string `[`ECRSoftVersion`](#group___properties_1gaf3f5e419754f0cfd62356858cedb8fdd) | Версия ПО ККТ
`bool `[`EKLZIsPresent`](#group___properties_1ga1e89a55941f34ac8e05dbbae2c1990d9) | ЭКЛЗ есть
`int `[`EKLZResultCode`](#group___properties_1ga27d0169261e3e22cf81dda5233645c4b) | Код ошибки ЭКЛЗ
`std::string `[`EmailAddress`](#group___properties_1gaa347e8c6af4cba7c29bc0758c368e9fe) | Еmail отправителя
`int `[`ErrorCode`](#group___properties_1ga5ff36a24ca4cf258b1a3a7648fe28122) | Код ошибки
`std::string `[`ErrorDescription`](#group___properties_1gae91f853b77baf093a8ebdfa0b4f9e88c) | Описание ошибки
`std::string `[`FieldName`](#group___properties_1gaee098ac349bfb2adfeb404151f7906e8) | Название поля
`int `[`FieldNumber`](#group___properties_1ga4cb689bda2268d0f61303793ed83d373) | Номер поля
`int `[`FieldSize`](#group___properties_1ga7e3f157d28349bac5cdcfb5851610de3) | Размер поля
`bool `[`FieldType`](#group___properties_1gac4606d6530ecebd5a3ef1ce16b195a37) | Тип поля
`std::string `[`FileName`](#group___properties_1gad386d85fb8b46c18bdf5625d110152bb) | Имя файла
[`TFinishDocumentMode`](#classclassic__interface_1aa52a121fdefdf3090ece9c6c5c5813c2)` `[`FinishDocumentMode`](#group___properties_1ga01a900ae13f1fdd3c6ad2d5c9f594e9a) | Режим завершения документа
`int `[`FirstLineNumber`](#group___properties_1ga30273c8603305862c127c17416f34917) | Номер первой линии
`std::time_t `[`FirstSessionDate`](#group___properties_1ga72e84737db283fbd9ccd3b39f92b1345) | Дата первой смены
`int `[`FirstSessionNumber`](#group___properties_1gaaf6a0033038909ddbef52c00ab5b1b2c) | Номер первой смены
`uint32_t `[`FiscalSign`](#group___properties_1ga13904644ef4bed7bb13650de7e453896) | Фискальный признак.
`std::string `[`FiscalSignAsString`](#group___properties_1ga26eabd86b4ca8d1d04fb94731d661803) | Фискальный признак документа в виде строки
`std::string `[`FiscalSignOFD`](#group___properties_1gab4bd3b93b20b2ee14fa58281a139117d) | Фискальный признак ОФД
`bool `[`FM1IsPresent`](#group___properties_1ga0239af188b634d2836ddbdf1e569238d) | ФП1 есть
`bool `[`FM2IsPresent`](#group___properties_1ga70bec8adfda42e498a4c0618930d6f54) | ФП2 есть
`int `[`FMBuild`](#group___properties_1ga519684e7b11b3651f41306ab15a15182) | Сборка ФП
`int `[`FMFlags`](#group___properties_1gaaf74416322daf9f53b3a638c48756358) | Флаги ФП
`bool `[`FMOverflow`](#group___properties_1ga666512055f658d695f1011a612ad1ed2) | Переполнение ФП
`int `[`FMResultCode`](#group___properties_1ga9e9f1763bd130be5b6a2467c255ac3ce) | Код ошибки ФП
`std::time_t `[`FMSoftDate`](#group___properties_1ga311a2f6b050af597b31162679edd076d) | Дата ПО ФП
`std::string `[`FMSoftVersion`](#group___properties_1ga66dbd8aebd4b9e25729106e9fdde6e41) | Версия ПО ФП
`int `[`FNCurrentDocument`](#group___properties_1gaff8cbe3832055db6a57b61026fc97164) | Текущий документ ФН
`int `[`FNDocumentData`](#group___properties_1gad5b5c652f08486943e4361a7368c7e67) | Данные документа ФН
`int `[`FNLifeState`](#group___properties_1ga542cac64476ec8a6c18a8fc66f751238) | Состояние жизни ФН
`int `[`FNSessionState`](#group___properties_1ga0431a9a398f15b87ebc5be3bfe399783) | Состояние смены ФН
`int `[`FNSoftType`](#group___properties_1ga6e04a875c107f886f123ae9e5768c295) | Тип программного обеспечения ФН
`std::string `[`FNSoftVersion`](#group___properties_1ga6ddd6c8f92b8a13b9656fb683c2cc32d) | ФН версия
`int `[`FNWarningFlags`](#group___properties_1ga1fae5eee07e5cda77c47e5d681cf181e) | Флаги предупреждения ФН
`int `[`FontCount`](#group___properties_1gad778b2d8a5b80cc261a2a7d98eff8ff1) | Количество шрифтов
`int `[`FontType`](#group___properties_1ga531c8f124e4e5e5d5bdffaa9cbd6db4d) | Тип шрифта
`int `[`FreeRecordInFM`](#group___properties_1ga643ec6da2277ff7ecbb80a8dfc9037d4) | Количество свободных записей в ФП
`int `[`FreeRegistration`](#group___properties_1ga874f4db4e827ed2dc7f5f810a910ce31) | Количество оставшихся перерегистраций
`std::string `[`GTIN`](#group___properties_1gaf0f531376f02c18deeebf4db9df632a6) | Код маркировки товара
`int `[`InfoExchangeStatus`](#group___properties_1ga5b8b805fccc5bc42a108cdff8805ed3a) | Статус информационного обмена
`std::string `[`INN`](#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) | ИНН
`std::string `[`IPAddress`](#group___properties_1ga602f794dea1ade895214d1ab5dd50a2d) | IP адрес
`bool `[`IsBatteryLow`](#group___properties_1ga4fd0b50eaff821a521ce2be9bb6c296a) | Низкое напряжение на батарее
`bool `[`IsDrawerOpen`](#group___properties_1ga29b96e6485d097cf49bf1a09c2d67816) | Денежный ящик открыт
`bool `[`IsEKLZOverflow`](#group___properties_1gac6f00807c1765d454afef247268219de) | Переполнение ЭКЛЗ
`bool `[`IsFM24HoursOver`](#group___properties_1ga3c936a6db02dec62493c2f92df3beb2c) | 24 часа в ФП кончились
`bool `[`IsFMSessionOpen`](#group___properties_1ga051332d00aed8ac0ed056dd59da313ea) | Смена в ФП открыта
`bool `[`IsLastFMRecordCorrupted`](#group___properties_1gabb0930fccf6080f105be132b7440183e) | Последняя запись в ФП испорчена
`bool `[`IsPrinterLeftSensorFailure`](#group___properties_1ga44df969fd301a1fb54da3a8201c62b5a) | Отказ левого датчика печатающего механизма
`bool `[`IsPrinterRightSensorFailure`](#group___properties_1gaa2db88a07f2a924e56537180d7a928f2) | Отказ правого датчика печатающего механизма
`bool `[`JournalRibbonIsPresent`](#group___properties_1gaff74dbdff4aa2bb8c4d8b09304f1c5de) | Рулон операционного журнала есть
`bool `[`JournalRibbonLever`](#group___properties_1ga2e8b5bd876fd4754bb1b4dd6051872f7) | Рычаг термоголовки операционного журнала
`bool `[`JournalRibbonOpticalSensor`](#group___properties_1gafaa185f720ddeebb06b3b7a9eb759090) | Оптический датчик операционного журнала
`std::string `[`KKTRegistrationNumber`](#group___properties_1ga222bf2fe1ebe04dd720ef0d67671d285) | Регистрационный номер ККТ
`int `[`LastLineNumber`](#group___properties_1ga744b69023c66e796342399773d14a113) | Номер последней линии
`std::time_t `[`LastSessionDate`](#group___properties_1ga0827c6858dc5645a6939c3a037b7ceba) | Дата последней смены
`int `[`LastSessionNumber`](#group___properties_1ga6a55f42fec0fe611a871c8ec6629e0db) | Номер последней смены
`std::string `[`License`](#group___properties_1gac91d0ac1f858504fb2eb207c076ed95b) | Лицензия
`bool `[`LicenseIsPresent`](#group___properties_1ga3b3faeb91c69362caa1e2a639767af4b) | Лицензия есть
`bool `[`LidPositionSensor`](#group___properties_1ga51bd1861090b0ecfff029e0038d0e544) | Датчик крышки корпуса
`std::string `[`LineData`](#group___properties_1ga5bb24c678cca8db303569a2164c605f8) | Графическая информация
`std::string `[`LineDataHex`](#group___properties_1gabdb1e9f5fa20d7d572f0eed25d08d155) | Графическая информация HEX.
`int `[`LineNumber`](#group___properties_1gad0a811b2f409073c515f133a987b4121) | Номер линии
`bool `[`LineSwapBytes`](#group___properties_1gad1556a7bba81b678e3e89292f30ce367) | Переворачивать байты при печати линии
`int `[`LogicalNumber`](#group___properties_1gac50764c5755aa43bfd580923ed467676) | Номер в зале
`int `[`MarkingType`](#group___properties_1gabdf9dd0d02784a4ef4bd89730ba496ab) | Тип маркировки товара
`int `[`MAXValueOfField`](#group___properties_1ga74cddf11c0452fe8becf520cb21078cb) | Максимальное значение поля
`int `[`MessageCount`](#group___properties_1gaeba57bd8e6d2f8ed15419c3b498f46b3) | Количество сообщений
`int `[`MessageState`](#group___properties_1ga3199f997c149048e5a26e34b69515de6) | Состояние сообщения
`int `[`MINValueOfField`](#group___properties_1ga741a2b3527352092cbf617f4061fcf59) | Минимальное значение поля
`int `[`ModelParamCount`](#group___properties_1ga08bcb3317351607f50aac6bba79abbbd) | Количество параметров модели
`int `[`ModelParamNumber`](#group___properties_1gab05637186120f1fb36fa09090ba19304) | Номер параметра модели
`int `[`ModelParamValue`](#group___properties_1ga3c63f0ffb0fbfd727386cff075c5ac2c) | Значение параметра модели.
`std::string `[`NameCashReg`](#group___properties_1gaea5e9e703d3bf84f9471879ceb880ef0) | Название денежного регистра
`std::string `[`NameCashRegEx`](#group___properties_1ga6a65974f3f3bdaf8033e2910168dca09) | Имя расширенного денежного регистра
`std::string `[`NameOperationReg`](#group___properties_1gaf64f749f1820789668fb70294a9236d2) | Название операционного регистра
`int `[`NewPasswordTI`](#group___properties_1ga0bde93863a3542c7504c547c8eebd0c5) | Новый пароль НИ
`uint32_t `[`NewSCPassword`](#group___properties_1gaeaedc9765c92a31541173e1ae5a90927) | Новый пароль ЦТО
`int `[`OFDPollPeriod`](#group___properties_1ga045cbe670e913ab95c483c7912b42e5c) | Пауза между сессиями обмена с ОФД
`int `[`OFDPort`](#group___properties_1ga98a0ffdc090ba0ab280b91fe617e8fb8) | Порт ОФД
`std::string `[`OFDServer`](#group___properties_1ga165a1630151648125e00824c63c0dee5) | Адрес сервера ОФД
`bool `[`OFDTicketReceived`](#group___properties_1ga9308989079a8e3e92638c64adff668d4) | Получена ли квитанция из ОФД
`int `[`OpenDocumentNumber`](#group___properties_1ga082b090db914cc21878bc6b4fa5f429a) | Сквозной номер документа
`int `[`OperationType`](#group___properties_1gac8de020d0736a035e36292c47458858e) | Тип операции
`int `[`OperatorNumber`](#group___properties_1ga3a66e87b5b90efab035ce356125493bb) | Порядковый номер оператора, чей пароль был введен
`uint32_t `[`Password`](#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) | Пароль для исполнения метода драйвера
`int `[`PaymentItemSign`](#group___properties_1ga8579b8d1cca2f6015428abb95d1f7ff4) | Признак предмета расчета
`int `[`PaymentTypeSign`](#group___properties_1gadd0f8ac33dacda1e13622262994e253d) | Признак способа расчета
`bool `[`PointPosition`](#group___properties_1gad35ce9a101ce8cabc9054214d8b7ca54) | Положение точки
`int `[`PortNumber`](#group___properties_1ga9ae86a3514cba0e464401a23bea14be8) | Номер порта
`double `[`PowerSourceVoltage`](#group___properties_1gad3c3d9f843fe03bacd59d5ee9381f2be) | Напряжение источника питания
`bool `[`PresenterIn`](#group___properties_1ga217de8834e31d4a651f97006e0e61481) | Вход накопителя
`bool `[`PresenterOut`](#group___properties_1ga21ad950d2ade6135462f68403c91cc87) | Выход накопителя
`int64_t `[`Price`](#group___properties_1gac626984dc492a9261fe787c046582a29) | Цена
`int `[`PrintBarcodeText`](#group___properties_1ga3b4e13e831759297a0818e4b0ba8f8f3) | Печать текста штрих-кода
`int `[`PrintWidth`](#group___properties_1ga35d9d2f39eff42283b9815d452292668) | Ширина печати
`int `[`ProtocolType`](#group___properties_1ga08aea3e5990ace4e5f4209fc6c5ba9e1) | Тип протокола.
`double `[`Quantity`](#group___properties_1gae814bb9f78a2fe4e9add2ddbec374975) | Количество
`int `[`QuantityOfOperations`](#group___properties_1gaa28f4dc55a04baf0a2a75fe480b9b134) | Количество операций
`bool `[`QuantityPointPosition`](#group___properties_1ga8c4ec802038c1c3f6736029e0528a4ab) | Положение точки в количестве
`int `[`ReceiptNumber`](#group___properties_1ga92a06def2b034c92049049ace2a89f45) | Номер чека
`bool `[`ReceiptRibbonIsPresent`](#group___properties_1ga1049c26016c17173e49cd96ffa175418) | Рулон чековой ленты есть
`bool `[`ReceiptRibbonLever`](#group___properties_1gaca0f56870b04ec1d07c17bec2ebefaec) | Рычаг термоголовки чековой ленты
`bool `[`ReceiptRibbonOpticalSensor`](#group___properties_1gaa2f3c364e88edc530831a57127aa26bf) | Оптический датчик чековой ленты
`bool `[`ReconnectPort`](#group___properties_1ga6af34a909568335446e745ca8e8dcadc) | Переподключать соединение в случае отсутствия связи.
`int `[`RegisterNumber`](#group___properties_1gabcb5e2218cd292d08e684f5176279161) | Номер регистра
`int `[`RegistrationNumber`](#group___properties_1gad883d00ab08f0c16eabfbb842524a7d6) | Количество перерегистраций
`int `[`RegistrationReasonCode`](#group___properties_1ga01f90fa001f9c26aaa176822b79e13a1) | Код причины перерегистрации
`bool `[`ReportType`](#group___properties_1ga54b90800c63e7744a7d1c5485f7568ae) | Тип отчёта
`int `[`ReportTypeInt`](#group___properties_1gafa398ecf9159c774cc9d6bac7589d1c7) | Тип отчета
`int `[`RequestType`](#group___properties_1ga4f02124cd8c40b0f3b37bb0b79977941) | Тип запроса
`int `[`ResultCode`](#group___properties_1gaa80cbc9da382cd9be76d05f400556cf5) | Код ошибки
`std::string `[`ResultCodeDescription`](#group___properties_1ga21bb38376b6409821ac21acdc1e7a311) | Описание кода ошибки
`std::string `[`RNM`](#group___properties_1gab0ab67d93a73bd04342af7fc26c334c2) | РНМ
`int `[`RoundingSumm`](#group___properties_1gad369aa0091126bbf115d648b10faadf3) | Сумма округления
`int `[`RowNumber`](#group___properties_1gac048d4ec406d94f795937f6c98cef123) | Номер ряда
`int `[`RunningPeriod`](#group___properties_1ga21196e28b3afa8b140f19af1156120d1) | Период прогона
`uint32_t `[`SCPassword`](#group___properties_1ga055b7a4bb233b13f89be9a1f66b64891) | Пароль ЦТО.
`std::string `[`SerialNumber`](#group___properties_1gaa32777d960697ab6c945a6501b1827fe) | Заводской номер
`int `[`SessionNumber`](#group___properties_1gaf553f965df1812894895877cb4d43da0) | Номер смены
`bool `[`ShowProgress`](#group___properties_1gaaefa0960a59890f92368f03fb796e26b) | Показывать прогресс
`bool `[`ShowTagNumber`](#group___properties_1ga4338eb757715a10703cedd0e8677e0d7) | Выводить номер тэга
`bool `[`SkipPrint`](#group___properties_1ga4e67b10329adca88a8f624588db0f850) | Не печатать чек
`int `[`SKNOStatus`](#group___properties_1ga2ee36a0c5ea7bdc08ec9227bfded5964) | Статус СКНО
`bool `[`SlipDocumentIsMoving`](#group___properties_1ga3bc36beefe338b84037d611151520c58) | Подкладной документ проходит
`bool `[`SlipDocumentIsPresent`](#group___properties_1ga64edbded5f00be83bcb2df674966ad4d) | Подкладной документ есть
`std::string `[`StringForPrinting`](#group___properties_1ga6464258ce5e87133cb41f79db27213b5) | Строка для печати
`int `[`StringQuantity`](#group___properties_1ga1e085fa78324a8a1f3641c3dc268ea06) | Количество строк
`int64_t `[`Summ1`](#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) | Сумма1.
`int64_t `[`Summ10`](#group___properties_1gac32b675993b12f9f363654ed6f883dc0) | Сумма10.
`int64_t `[`Summ11`](#group___properties_1ga7fd22c7997758962c197d46de61eeffe) | Сумма11.
`int64_t `[`Summ12`](#group___properties_1ga938dad2c1564af35e514989dc4296625) | Сумма12.
`int64_t `[`Summ13`](#group___properties_1ga61a458c2448665929f94045992b4f7fe) | Сумма13.
`int64_t `[`Summ14`](#group___properties_1ga5bccaa379c46bbb5a49b0ff18167156d) | Сумма14.
`int64_t `[`Summ15`](#group___properties_1ga1d5b05fefc64523cc5de518e30703951) | Сумма15.
`int64_t `[`Summ16`](#group___properties_1gab578653a3da1248e92b5c4a1e572446c) | Сумма16.
`bool `[`Summ1Enabled`](#group___properties_1ga7ea720f192e5048458edfc4113c76387) | Сумма1 вкл
`int64_t `[`Summ2`](#group___properties_1gae72561e31be15f48c238c6d405237446) | Сумма2.
`int64_t `[`Summ3`](#group___properties_1ga6aa74e872033dd4becbfb8a7eb10fec8) | Сумма3.
`int64_t `[`Summ4`](#group___properties_1ga1427c65b8ab695dc9acfe81b6ad29a7c) | Сумма4.
`int64_t `[`Summ5`](#group___properties_1gaaa413f918ef3ce78926c42b4849aaae5) | Сумма5.
`int64_t `[`Summ6`](#group___properties_1gacadcc50af0653404274b90cd6aa16f1c) | Сумма6.
`int64_t `[`Summ7`](#group___properties_1gabcf5ffaf4ad76016ce20f3e73c361796) | Сумма7.
`int64_t `[`Summ8`](#group___properties_1gad0454ca0bbf08b3afd37d2eb0570b254) | Сумма8.
`int64_t `[`Summ9`](#group___properties_1gaa25f0adf4dd0ef8493899cfdefaede2d) | Сумма9.
`int `[`SwapBytesMode`](#group___properties_1gaf01e4c0410b7684daf7fef29eb54cb07) | Режим переворачивания байта
`uint32_t `[`SysAdminPassword`](#group___properties_1gad42a337ed27635456e0329b2836ea2fa) | Пароль системного администратора.
`std::string `[`TableName`](#group___properties_1gaef22f403b4d48bf4bf7b733ab4e65279) | Название таблицы
`int `[`TableNumber`](#group___properties_1gad68b86360e0bb5c873486657593dc0d2) | Номер таблицы
`int `[`TagID`](#group___properties_1ga279fcccff50e14570aa7c10f8ec3d831) | Идентификатор STLV-тега
`int `[`TagNumber`](#group___properties_1gabe8221e301f5a8f0a240ba10de05ed5f) | Номер тега
`int `[`TagType`](#group___properties_1ga9d13eb74d5ea42cb2e3a14a7f2ee1822) | Тип тега
`std::string `[`TagValueBin`](#group___properties_1gaad248f6356391a221b66b26ab437540e) | Значение тега с бинарными данными
`std::time_t `[`TagValueDateTime`](#group___properties_1ga85f591e34184b62d10463f943706c40a) | Значение тега с датой и временем
`double `[`TagValueFVLN`](#group___properties_1gaec5ab07f394d955b02af1409214e2e66) | Значение тега с плавающей запятой
`int `[`TagValueInt`](#group___properties_1ga2225c0cc66cd59ff7ae4e3311c98deff) | Значение целочисленного тега
`int `[`TagValueLength`](#group___properties_1gab98ffdfbf5de1d6531ef117740378f21) | Количество байт длины значения тега
`std::string `[`TagValueStr`](#group___properties_1gad7a895238bbb2dc60630f7f1107f9ce2) | Строковое значение тега
`int `[`Tax1`](#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) | Налог1.
`int `[`Tax2`](#group___properties_1gab3463493b1f908451766ff50536680c2) | Налог2.
`int `[`Tax3`](#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) | Налог3.
`int `[`Tax4`](#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) | Налог4.
`int `[`TaxType`](#group___properties_1ga9d77bd41c785a8738cb015c4824b342f) | Код налогообложения
`int64_t `[`TaxValue`](#group___properties_1ga1614328b324a50e74b7601e2255e84af) | Сумма налога
`int64_t `[`TaxValue1`](#group___properties_1gaab81feb3f7dad4d277ae24ba9858caa9) | Значение налога 1.
`int64_t `[`TaxValue2`](#group___properties_1ga2338801f6d30e903009b377c7ff15e38) | Значение налога 2.
`int64_t `[`TaxValue3`](#group___properties_1ga91a8e70fcf9f598a3ad6608f6119bc00) | Значение налога 3.
`int64_t `[`TaxValue4`](#group___properties_1gaf97f61e092455223ca53ee90bceb9a1f) | Значение налога 4.
`int64_t `[`TaxValue5`](#group___properties_1ga4245895b0baa243241ce9dbde46c956f) | Значение налога 5.
`int64_t `[`TaxValue6`](#group___properties_1gaab60ad9b855484028103df3b7d05801d) | Значение налога 6.
`bool `[`TaxValueEnabled`](#group___properties_1gab43c70068f2161777d97b26b7b586c52) | Значение налога1 вкл
`int `[`TCPPort`](#group___properties_1ga166035cf8962a2b2f63580742cb94dd6) | Порт TCP.
`std::time_t `[`Time`](#group___properties_1gab79182d92947d482f5416b0869d8ca96) | Время
`std::time_t `[`Time2`](#group___properties_1gaae83c7d5b17dc251e6d2a16b11bbe609) | Время2.
`int `[`Timeout`](#group___properties_1gaff72342cdd17b70e3492fea137e098a2) | Тайм-аут приема байта
`std::string `[`TimeStr`](#group___properties_1gaf1b548156a331805cb75ad375a9c01ef) | Время cтрока
`std::vector< uint8_t > `[`TLVData`](#group___properties_1ga6af40dabb609ba89f9a173f0c09ff563) | Данные TLV.
`std::string `[`TransferBytes`](#group___properties_1ga2544be7b682bacc0635b22e9d850db91) | Посылаемые байты
`bool `[`TypeOfLastEntryFM`](#group___properties_1ga17c9da66f4d43c074e436b9226365237) | Тип последней записи ФП
`bool `[`TypeOfSumOfEntriesFM`](#group___properties_1ga15bf4da50ad8b73df6b8e524701b0779) | Тип суммы записей ФП
`int `[`UCodePage`](#group___properties_1gafdb1c7155b329a55fc5d748d21fb8c69) | Кодовая страница
`std::string `[`UDescription`](#group___properties_1ga24f47dd70f42fa150d3c86b7e5e563a8) | Название устройства
`int `[`UMajorProtocolVersion`](#group___properties_1gadf85fa929a78d9a159581ede8d44410c) | Версия протокола
`int `[`UMajorType`](#group___properties_1ga1a25392080f3d6898d7a8f003c2b8954) | Тип устрйоства
`int `[`UMinorProtocolVersion`](#group___properties_1ga3c466baf35a25fe4ae39e09863598263) | Подверсия протокола
`int `[`UMinorType`](#group___properties_1ga7d0cfe2ce2667717908baeddccb08c09) | Подтип устройства
`int `[`UModel`](#group___properties_1ga62703cf9187afe6acfdbc2e90c97d185) | Модель устройства
`bool `[`UseIPAddress`](#group___properties_1ga4f6e6c91a01d4ea7977c718222d278b3) | Использовать IP адрес
`bool `[`UseJournalRibbon`](#group___properties_1ga388b9d3758d551e62bf07a981ae564ab) | Использовать ленту операционного журнала
`bool `[`UseReceiptRibbon`](#group___properties_1ga68f90c0a96ac48b90b078d1a02bb47b9) | Использовать чековую ленту
`bool `[`UseSlipDocument`](#group___properties_1gaaf34291bc156ce429d52a6d11c4a39d3) | Использовать подкладной документ
`int `[`ValueOfFieldInteger`](#group___properties_1ga05a9bf198ba74a0e9a073c6b1b98a950) | Значение поля целое
`std::string `[`ValueOfFieldString`](#group___properties_1ga1fdc714fb8b2e2b9bcbb46693df3f0b7) | Значение поля строка
`int `[`ValueOfFunctionInteger`](#group___properties_1ga57f9af4b51bc01456abc36c73004ea35) | Значение фунции устройства, в зависимости от свойства
`std::string `[`ValueOfFunctionString`](#group___properties_1gac511c370e60605a9eb1ae2de9db2b23f) | Значение функции устройства строковое
`int `[`WaitForPrintingDelay`](#group___properties_1gae78871457f286240fde576cd9be0602a) | Задержка ожидания печати.
`int `[`WorkMode`](#group___properties_1ga74ca576dec504e454333aacb1bd40f1f) | Режим работы
`enum `[`Barcode2DType`](#classclassic__interface_1a0288d8d3ab3c5b4a1fc256414a6b6cb8) | The Barcode2DType enum.
`enum `[`BarcodeLineType`](#classclassic__interface_1a5c1f7e49f3f600dc822a4ce86f452b41) | The BarcodeLineType enum Тип штрих-кода для метода PrintBacodeLine.
`enum `[`BarcodeTextPosition`](#classclassic__interface_1a564410b88723f47b06580380f8a67b16) | The BarcodeTextPosition enum Положение текста при печати штрих-кода. Используется методами [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63).
`enum `[`DeviceFunctionEnumeration`](#classclassic__interface_1ae7a20684dc499519c5320949a0dd9f1b) | 
`enum `[`DevicePropertiesEnumeration`](#classclassic__interface_1a766483e95fd887b05fe1b450b817089a) | The DevicePropertiesEnumeration enum целые можно передавать в Set_ModelParamNumber.
`enum `[`ESwapBytesMode`](#classclassic__interface_1a82c61c6fe2c4c098b6442df76bf93d08) | 
`enum `[`PrinterMode`](#classclassic__interface_1a527f37e2a8a8e345d1f6ac9e40ef3bf5) | The PrinterMode enum Режим ФР
`enum `[`PrinterSubmode`](#classclassic__interface_1ac50b424e849df3d81bb607092ed0747f) | 
`enum `[`TBarcodeAlignment`](#classclassic__interface_1aea44d022b388983319024d29f2b5db21) | The TBarcodeAlignment enum Выравнивание штрих-кода
`enum `[`TBinaryConversion`](#classclassic__interface_1a15d177de579453fd56df8a0fd14b1675) | Режим конвертации двоичных данных
`enum `[`TCodePage`](#classclassic__interface_1a54229567e7ad319b95fe0d0d09c28f66) | 
`enum `[`TConnectionType`](#classclassic__interface_1afb1ceaa017836b6d4e0afaabc7c4e231) | Тип подключения
`enum `[`TFinishDocumentMode`](#classclassic__interface_1aa52a121fdefdf3090ece9c6c5c5813c2) | Режим завершения документа

## Members

####  bool AutoEoD<a name="group___properties_1gae17ff90b0d20fbdac4f125047c20744d"></a> 

Автоматичесий обмен с ОФД средствами драйвера

Передача данных в ОФД средствами драйвера (Ethernet over Driver). Если включено - драйвер в отдельном потоке опрашивает принтер и обмениватся данными с ОФД. Настройки соединения берутся из таблицы "Параметры ОФД".

Для работы необходимо выставить поле "Режим обмена с ОФД" в 0. (Таблица 21: "Сетевые интерфейсы", Поле: 2) настройка вступает в силу после перезапуска ККТ.

Методы доступа: [Get_AutoEoD](Getters_Setters#group___properties_1gac766a3c5f24f22b8ce8f7e634b3e44c8), [Set_AutoEoD](Getters_Setters#group___properties_1ga564be3a6b75907584fa1c6f0e74fb018)

####  std::string BarCode<a name="group___properties_1ga4b92dbeea0587cfc982db96e7a1dab3a"></a> 

Штрих-код, печатаемый на чеке

Методы доступа: [Get_BarCode](Getters_Setters#group___properties_1ga3effa410614c5f0c3002831dc081ee77), [Set_BarCode](Getters_Setters#group___properties_1gac2dd3cc201b7f16980e4df96f50a1e7d)

Используется методами: [PrintBarCode](Methods#group___base_methods_1gae0cf3dbe4168e844d0a146545021ba81)

#### [TBarcodeAlignment](#classclassic__interface_1aea44d022b388983319024d29f2b5db21) BarcodeAlignment<a name="group___properties_1gaa856db022cefb02162c91ba32804fe63"></a> 

Выравнивание штрих-кода

Задает выравнивание штрих-кода

Используется методами: [PrintBarcodeGraph](Unimplemented-Methods#group___unimplemented_1gab194de7288cd6808c801f96b3470d412), [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63).

Методы доступа: [Get_BarcodeAlignment](Getters_Setters#group___properties_1gaee6a7370f26eeca6aa66a5ff6e9bac79), [Set_BarcodeAlignment](Getters_Setters#group___properties_1ga4e0534c902d65a2b639a04cbef2ed3d5)

####  int BarcodeDataLength<a name="group___properties_1gad9682d5c5819f7aff03e055873e6db48"></a> 

Длина данных штрих-кода

Используется методами: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c)

Методы доступа: [Get_BarcodeDataLength](Getters_Setters#group___properties_1gade2d8050d415653b931210107b9fcbd4), [Set_BarcodeDataLength](Unimplemented-Methods#group___unimplemented_1gaa642aac54f8e5c80fbb3df0a426c5986)

####  std::string BarcodeHex<a name="group___properties_1gad263ba2d96725b0dfee632ae47022fb8"></a> 

Строка с двоичными данными штрих-кода

Задает двоичные данные для методов печати штрих-кодов, преобразует строку вида "AA BB CC" в двоичные данные и помещает в [BarCode](Getters_Setters#group___properties_1ga4b92dbeea0587cfc982db96e7a1dab3a) в таком случае данные [BarCode](Getters_Setters#group___properties_1ga4b92dbeea0587cfc982db96e7a1dab3a) будут интерпретированы как двоичные

Методы доступа: [Get_BarcodeHex](Getters_Setters#group___properties_1gae4e2b92e232b21e5b71f7c6c43bc075b), [Set_BarcodeHex](Getters_Setters#group___properties_1ga10db330ca990c69b17448b3d635fbbe0)

####  int BarcodeParameter1<a name="group___properties_1gad22bb8addd2009d32a7c0e634a87bdc9"></a> 

Параметр штрих-кода 1.

Параметр штрих-кода 
**See also**: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c)

Используется методами: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c), [LoadAndPrint2DBarcode](Methods#group___base_methods_1ga444bdaa69dbfaec59edfc2c369d049c1)

Методы доступа: [Get_BarcodeParameter1](Getters_Setters#group___properties_1ga22b987d0e6ebaa0bb7c71ee61bbe78bb), [Set_BarcodeParameter1](Getters_Setters#group___properties_1gac01c971c3c2388b23dcef3fbe8ecfe8a)

####  int BarcodeParameter2<a name="group___properties_1ga3f41517cc7af9d527ca263ed686c2671"></a> 

Параметр штрих-кода 2.

Параметр штрих-кода 
**See also**: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c)

Используется методами: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c), [LoadAndPrint2DBarcode](Methods#group___base_methods_1ga444bdaa69dbfaec59edfc2c369d049c1)

Методы доступа: [Get_BarcodeParameter2](Getters_Setters#group___properties_1gae75610f8d2f9f6fe6189810367db992f), [Set_BarcodeParameter2](Getters_Setters#group___properties_1ga9b0e8421a8f5b02ca826f24ec0e1af96)

####  int BarcodeParameter3<a name="group___properties_1ga9bf642228f289326d3c9a524876b4b7b"></a> 

Параметр штрих-кода 3.

Параметр штрих-кода 
**See also**: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c)

Используется методами: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c), [LoadAndPrint2DBarcode](Methods#group___base_methods_1ga444bdaa69dbfaec59edfc2c369d049c1)

Методы доступа: [Get_BarcodeParameter3](Getters_Setters#group___properties_1ga1c9023980b1928871bf8315a29635604), [Set_BarcodeParameter3](Getters_Setters#group___properties_1ga239faff5bfb1d064c13efb6e495d5af5)

####  int BarcodeParameter4<a name="group___properties_1ga9ad6225ae554c470a8b663c450b89527"></a> 

Параметр штрих-кода 4.

Параметр штрих-кода 
**See also**: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c)

Используется методами: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c), [LoadAndPrint2DBarcode](Methods#group___base_methods_1ga444bdaa69dbfaec59edfc2c369d049c1)

Методы доступа: [Get_BarcodeParameter4](#group___properties_1gaddea6c45388afdfe4a1216a96a1ceb1d), [Set_BarcodeParameter4](#group___properties_1gabbf5fe540a2f0929723267c2fce84c86)

####  int BarcodeParameter5<a name="group___properties_1ga273087d96bff363719e6553794b81b52"></a> 

Параметр штрих-кода 5.

Параметр штрих-кода 
**See also**: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c)

Используется методами: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c), [LoadAndPrint2DBarcode](Methods#group___base_methods_1ga444bdaa69dbfaec59edfc2c369d049c1)

Методы доступа: [Get_BarcodeParameter5](#group___properties_1ga81fdff3ec41bc20a63b8cf67aef69f0f), [Set_BarcodeParameter5](#group___properties_1ga26e9d9cbaff0ff639584776ffc16ca08)

####  int BarcodeStartBlockNumber<a name="group___properties_1gafa9e3d69d6f11d9872fb8ea9e2ed20a5"></a> 

Номер начального блока данных

Данные двухмерного штрих-кода предварительно загружаются в блоки по 64байта данных. Всего в ККТ 127 блоков по 64 байта.

Используется методами: [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c), [LoadAndPrint2DBarcode](Methods#group___base_methods_1ga444bdaa69dbfaec59edfc2c369d049c1)

Методы доступа: [Get_BarcodeStartBlockNumber](Getters_Setters#group___properties_1gaac353e221a0e716c11076bca6fae014d), [Set_BarcodeStartBlockNumber](Getters_Setters#group___properties_1gaaef408f83c452f9fb2f3b7c134709146)

####  int BarcodeType<a name="group___properties_1gaf910ba9077524c95e29fc7a5c2e66e6b"></a> 

Тип штрих-кода

Задает тип штрих-кода. Допустимые значения:

Для методов [PrintBarcodeGraph](Unimplemented-Methods#group___unimplemented_1gab194de7288cd6808c801f96b3470d412), [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63):

Значение свойства  |Тип штрих-кода
--------- | ---------
0  |Code128A
1  |Code128B
2  |Code128C
3  |QR code
4  |Code39
5  |EAN13/8

Значения свойства для метода [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c):

Значение свойства  |Тип штрих-кода
--------- | ---------
0  |PDF 417
1  |DATAMATRIX
2  |AZTEC
3  |QR code

Используется методами: [PrintBarcodeGraph](Unimplemented-Methods#group___unimplemented_1gab194de7288cd6808c801f96b3470d412), [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63), [Print2DBarcode](Methods#group___base_methods_1ga3f44da1d9ef61dfd488ae5a91ef2378c)

Методы доступа: [Get_BarcodeType](Getters_Setters#group___properties_1gaf8eb0e6e2b5800ac56ad46a902829adb), [Set_BarcodeType](Getters_Setters#group___properties_1gad86e3a48a772aaeb03352858d1e1a964)

####  int BarWidth<a name="group___properties_1ga5ac91eeb16ee2b4d1dbf05d2a17a193b"></a> 

Ширина вертикальной линии в штрих-коде

Задает ширину штриха в точках. Рекомендуемое значение – 2.

Используется методами: [PrintBarcodeGraph](Unimplemented-Methods#group___unimplemented_1gab194de7288cd6808c801f96b3470d412), [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63).

Методы доступа: [Get_BarWidth](Getters_Setters#group___properties_1gab81bb6a87d1524fd20da524494fc3dd6), [Set_BarWidth](Getters_Setters#group___properties_1ga06461d9fdd712a1b7fde16634be1a531)

####  double BatteryVoltage<a name="group___properties_1ga7a1c48d39f588a82726c30f5d186a954"></a>

Напряжение на батарейке

Напряжение резервной батареи.

Методы доступа: [Get_BatteryVoltage](Getters_Setters#group___properties_1ga8fcce4606e1a864ce2f6c71ee4303604)

Модифицируется методом: [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  int BaudRate<a name="group___properties_1ga7e4c828dee1575dd1499bb5965fd11fa"></a>

Скорость обмена.

Скорость обмена между ККМ и подключенным к ней устройством. Соответствие значения параметра и скорости обмена приведены в таблице:

Значение параметра BaudRate  |Скорость обмена, бод
--------- | ---------
0  |2400
1  |4800
2  |9600
3  |19200
4  |38400
5  |57600
6  |115200

Методы доступа: [Get_BaudRate](Getters_Setters#group___properties_1ga6bcb9c1039e93849d5c302132c733ee2), [Set_BaudRate](Getters_Setters#group___properties_1ga795ab2dc3107be1cc6d39125a66c0fa4)

Используется методами: [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)

#### std::vector< uint8_t > BlockData<a name="group___properties_1gafcbf4dd6dd67abe7ea7666a64a6cac00"></a>

Блок данных для загрузки

Используется методом: [LoadBlockData](Methods#group___base_methods_1gafd6614e2fda8cb1f12ebe83702bb7411)

Методы доступа: [Get_BlockData](Getters_Setters#group___properties_1ga9a138c8a559b4f0df82750c8294a3244), [Set_BlockData](Getters_Setters#group___properties_1gab1eee0dc5282cc647e2ef7f7561dade5)

####  std::string BlockDataHex<a name="group___properties_1ga19bf75fed4b9ad0d6ddc4235d64416e4"></a> 

Блок данных для загрузки, в виде HEX строки

HEX строка, при передаче преобразуется в двоичные данные и помещается в [BlockData](#group___properties_1gafcbf4dd6dd67abe7ea7666a64a6cac00)

Методы доступа: [Get_BlockDataHex](Getters_Setters#group___properties_1ga59ea2c46eb1da0e799dda6ab1335b8ba), [Set_BlockDataHex](Getters_Setters#group___properties_1ga83686a05c0960ce3b482e2dcceb4a594)

####  int BlockNumber<a name="group___properties_1ga76d4dacae9956518c656467fd28ca820"></a> 

Номер блока

Порядковый номер блока данных

Используется методом: [LoadBlockData](Methods#group___base_methods_1gafd6614e2fda8cb1f12ebe83702bb7411)

Методы доступа: [Get_BlockNumber](Getters_Setters#group___properties_1ga8b0277479ef3b62e348d666039851338), [Set_BlockNumber](Getters_Setters#group___properties_1ga55610e7c295eff110b0bb90b0f291728)

####  int BlockType<a name="group___properties_1ga0c12d5550a8d81180bcb43fa4b14093e"></a> 

Тип блока

Тип блока данных, в текущей версии ПО ККТ всегда 0 - данные двухмерного штрих-кода

Используется методом: [LoadBlockData](Methods#group___base_methods_1gafd6614e2fda8cb1f12ebe83702bb7411)

Методы доступа: [Get_BlockType](Getters_Setters#group___properties_1gabe2b651370e42c7889c2c2c7ba20009e), [Set_BlockType](Getters_Setters#group___properties_1gaecf7354e943fa3c023f17871daf76dce)

####  int CalculationSign<a name="group___properties_1gade588e032ba5ae65c0cb21420f129eb6"></a> 

Признак расчета

Диапазон значений:

* 1 – коррекция прихода, операция, при которой пользователь вносит денежные средства коррекции;

* 3 – коррекция расхода, операция, при которой пользователь изымает денежные средства.

Методы доступа: [Get_CalculationSign](Getters_Setters#group___properties_1ga5476301adc061c2f16fdf27baa81fbc0), [Set_CalculationSign](Getters_Setters#group___properties_1ga3f3259c0b9e56f7161df2c42a5d464f1)

Используется методами: [FNBuildCorrectionReceipt2](Methods#group___base_methods_1gaee9e3360c562ab9b43163bc42e9a61bf)

####  bool CapGetShortECRStatus<a name="group___properties_1gaf5fe8306f1bdc536b19fbf8e77dd2689"></a> 

Поддерживается короткий запрос состояния.

Возвращает True, если устройством поддерживается команда GetShortECRStatus, в противном случае возвращает False.

Модифицируется методами: [GetDeviceMetrics](Methods#group___base_methods_1ga2bd1f80e9edacb28abc8d5084437dc12)

Методы доступа: [Get_CapGetShortECRStatus](Getters_Setters#group___properties_1gad5e6081030d23f1f7b762e46c0e9b968)

####  bool CarryStrings<a name="group___properties_1ga0071462d26326a00cb3ddc0721971aa7"></a>

Переносить строки при печати

для моделей, поддерживаемых перенос

Используется методами: [PrintString](Methods#group___base_methods_1ga0d640642449312dabb64a9387d69b062), [PrintStringWithFont](Methods#group___base_methods_1gac5e40ec05a7e39f02513805a6f7ca0e6), [PrintWideString](Methods#group___base_methods_1ga725eaca6dddeb76eb900288ddde19cb4)

Методы доступа: [Get_CarryStrings](Getters_Setters#group___properties_1gab2ee895df9f4e386b1dbee2f63437031), [Set_CarryStrings](Getters_Setters#group___properties_1ga5449eecc491ee7243d7bbc8a7323ccae)

####  bool CenterImage<a name="group___properties_1ga9de6fb1ff0d1d153c45c79118fc9f71b"></a>

Центрировать картинку

Задает способ центрирования картинки. TRUE – с центрированием, FALSE – без центрирования.

Используется методом: [LoadImage](Methods#group___base_methods_1gad0d6f3a68c245eb2f2344538ccf9e11b)

Методы доступа: [Get_CenterImage](Getters_Setters#group___properties_1ga5f4e71150ce0677236d0a512d8fff39f), [Set_CenterImage](Getters_Setters#group___properties_1gad3bbdaed9a2ac331439df6639dc3c102)

####  int64_t Change<a name="group___properties_1ga26a131727825b870ea7565e8c4b7c202"></a>

Сдача

Свойство доступно только для чтения

Свойство, в котором хранится сумма сдачи. Задается в копейках.

Методы доступа: [Get_Change](Getters_Setters#group___properties_1ga44092bb69911aa150b719a0fd06fdab5)

Модифицируется методом: [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306)

####  int CharHeight<a name="group___properties_1ga6c185a72fe9bc2d870c460b8422b3868"></a>

Высота символа

Высота символа шрифта в точках.

Диапазон значений: 0..255.

Методы доступа: [Get_CharHeight](Getters_Setters#group___properties_1ga0b723f2a5730a845e285bcc4024de837)

Модифицируется методами: [GetFontMetrics](Methods#group___base_methods_1ga360a44e2d7d29d9db09fc268c5cfe539)

####  int CharWidth<a name="group___properties_1ga4e6d15d56faa0c35b8407a403ef673f8"></a> 

Ширина символа

Ширина символа шрифта в точках.

Диапазон значений: 0..255.

Методы доступа: [Get_CharWidth](Getters_Setters#group___properties_1ga4aa3a4dda6858950c3e0cbd425792328)

Модифицируется методами: [GetFontMetrics](Methods#group___base_methods_1ga360a44e2d7d29d9db09fc268c5cfe539)

####  int CheckType<a name="group___properties_1ga8c8729c0e051e112febacd4f7f9ee91d"></a>

Тип чека

Тип документа/чека.

Допустимые значения:

Тип операции [OpenCheck](Methods#group___base_methods_1ga9e42bf3304c2d0851258c305b8a6d817)/ФН методов  |Значение [OpenCheck](Methods#group___base_methods_1ga9e42bf3304c2d0851258c305b8a6d817)|Значение для ФН методов
--------- | --------- | ---------
продажа/приход  |0  |1
покупка/расход  |1  |3
возврат продажи/возврат прихода  |2  |2
возврат покупки/возврат расхода  |3  |4

Методы доступа: [Get_CheckType](Getters_Setters#group___properties_1gaf898485229cc47b3f02679bf131db585),[Set_CheckType](Getters_Setters#group___properties_1ga23424c8ae4294ef486f13333f55eb5c4)

Используется методами: [OpenCheck](Methods#group___base_methods_1ga9e42bf3304c2d0851258c305b8a6d817), [FNBuildCorrectionReceipt](Methods#group___base_methods_1ga83d6f56e4721143936f519bdd66e900c), [FNOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4).

####  int ComNumber<a name="group___properties_1gaf4922492ad150779fd11ad90b7afaa4e"></a>

Номер Com-порта

Номер Com-порта ПК к которому подсоединена ККМ.

Методы доступа: [Get_ComNumber](Getters_Setters#group___properties_1gabe016f117c77510281edb6fbc1c5b7cf), [Set_ComNumber](Getters_Setters#group___properties_1ga9864cc6f114cba6bd2d8723959448802)

Используется методами: [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)

####  std::string ComputerName<a name="group___properties_1ga6046eaa296c09da436f6dd209e379779"></a> 

Имя компьютера

Имя компьютера, к которому подключен ККТ.

Методы доступа: [Get_ComputerName](Getters_Setters#group___properties_1gab7d7053827784cb82ba325aced930ddf), [Set_ComputerName](Getters_Setters#group___properties_1ga234735746dfc2859f41e57213892b9d8)

Используется методами: [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)

####  bool Connected<a name="group___properties_1gae1ffa191751e6b146f8577a181c90db6"></a> 

Прочитать/Установить состояние соединения

Методы доступа: [Get_Connected](Getters_Setters#group___properties_1ga8f475a1661894dcc506c5ca0a4dac5fe)

####  int ConnectionTimeout<a name="group___properties_1ga6d5e4cd604542e3919fbb72c5d5d12b7"></a> 

Таймаут подключения.

Используется методом: [WaitForPrinting](Methods#group___base_methods_1ga932a7701315c342a59dd7c065a3a9dbc)

Методы доступа: [Get_ConnectionTimeout](Getters_Setters#group___properties_1ga1f17de66276f841ab5f8bf240a92b1d7), [Set_ConnectionTimeout](Getters_Setters#group___properties_1ga023a2b11eda81b3f2daa6a80a1ab7d51)

#### [TConnectionType](#classclassic__interface_1afb1ceaa017836b6d4e0afaabc7c4e231) ConnectionType<a name="group___properties_1ga8fcf59a045332990a484287abcfc0ce2"></a> 

Тип подключения к устройству

Значение по умолчанию – 0 (Локальное подключение)

Методы доступа: [Get_ConnectionType](Getters_Setters#group___properties_1ga61cc62dc4eaa30bdb694717368bb1733), [Set_ConnectionType](Getters_Setters#group___properties_1ga7cd3792b9405071f3b8b5409ca6158b5)

Используется методами: [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)

####  std::string ConnectionURI<a name="group___properties_1ga3dedb31f84703128282da2dea9b5debb"></a> 

URI для соединения с ККТ

Параметры соединения передаются после путя в схеме после символа '?' в виде key=value. Разделяются '&'

Общие параметры: 

параметр  |описание  |возможные значения  |По умолчанию  |спец. параметры
--------- | --------- | --------- | --------- | ---------
protocol  |тип протокола  |v1 - стандартный протокол ФР, v2 - альтернативный протокол.  |v1  |enq_mode в 0 - без ENQ перед каждой команды(по умолчанию), 1 - посылать ENQ перед каждой командой
timeout  |таймаут соединения/исполнения команды в миллисекундах  |число  |15000  |

Поддерживаемые схемы:

схема  |описание  |путь  |спец. параметры
--------- | --------- | --------- | ---------
tcp  |tcp сокет  |ip:[port] по умолчанию порт 7778  |
serial  |последовательный(COM/tty) порт  |для Windows COM#. для UNIX - полный путь или имя устройства в /dev/  |baudrate=115200 - скорость порта
btserial  |bluetooth rfcomm соединение  |адрес bluetooth устройства. пример: 000190C55E78  |
cdcacm  |соединение по cdcacm средствами драйвера  |любой. захватывается первое устройство с известными VID/PID  |

Примеры:

* serial://ttyUSB0?baudrate=115200&timeout=20000&protocol=v1

* tcp://192.168.1.120:7778?timeout=30000&protocol=v1

* btserial://000190C55E78?timeout=10000&protocol=v2

* cdcacm://shtrihfr?timeout=4000&protocol=v1

Методы доступа: [Get_ConnectionURI](Getters_Setters#group___properties_1ga47e996fe47f0ce1295c7e9766d5d2444), [Set_ConnectionURI](Getters_Setters#group___properties_1gaf2781315bada43fbbbb523ea419c67b9)

Используется методами: [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)

####  int64_t ContentsOfCashRegister<a name="group___properties_1ga4bf37ba40391ce0f28b91e1f7cc98e2b"></a>

Содержимое денежного регистра

Методы доступа: [Get_ContentsOfCashRegister](Getters_Setters#group___properties_1gaa3a767a8df9974f63e2c21a07bae0535)

Модифицируется методами: [GetCashReg](Methods#group___base_methods_1ga8d3f7652dddf0ee78840f3ac8a315a1b), [GetCashRegEx](Methods#group___base_methods_1gaeaf42b2f03c221c2d88e82f372ed4ad1)

####  int ContentsOfOperationRegister<a name="group___properties_1ga170b83665f39454e55b293a67dd286bf"></a>

Содержимое операционного регистра

Методы доступа: [Get_ContentsOfOperationRegister](Getters_Setters#group___properties_1gadfef90e6b7b67a136a277c5ab78b4b78)

Модифицируется методами: [GetOperationReg](Methods#group___base_methods_1gaf50a485a82d2866f0f9ff3427b1d8d54)

####  int CorrectionType<a name="group___properties_1gad1b31d0c95b9d0b5d0d3a95b926f3ced"></a> 

Тип коррекции

Диапазон значений: 0 – самостоятельно; 1 – по предписанию.

Методы доступа: [Get_CorrectionType](Getters_Setters#group___properties_1gafa453a3345bd4c8b54498bfdabf3802e), [Set_CorrectionType](Getters_Setters#group___properties_1ga2ad9dca0fc0c6179dbcb8e67655ad240)

Используется методами: [FNBuildCorrectionReceipt2](Methods#group___base_methods_1gaee9e3360c562ab9b43163bc42e9a61bf)

####  std::string CustomerEmail<a name="group___properties_1gafe45016c6cf01291471bcc9397ac957f"></a> 

EmailПользователя

Телефон или е-mail покупателя.

Методы доступа: [Get_CustomerEmail](Getters_Setters#group___properties_1ga6d1a08d26d4981d067e4cb0c310c5bbb), [Set_CustomerEmail](Getters_Setters#group___properties_1ga819b86c3b2355a79da66316927286a64)

Используется методами: [FNSendCustomerEmail](Methods#group___base_methods_1ga6cd8be0e618bb820b857d4b599643787).

####  bool CutType<a name="group___properties_1ga9e0468f9acab4e8b26833c1fdf1e856c"></a> 

Тип отрезки

Признак типа отрезки чека: TRUE – неполная отрезка, FALSE – полная отрезка.

Используется методами: [CutCheck](Methods#group___base_methods_1ga0a1172b1480c461dd17352c7b425c0ac)

Методы доступа: [Get_CutType](Getters_Setters#group___properties_1ga06b0e082849fe443ad5e9391fc9708d1), [Set_CutType](Getters_Setters#group___properties_1ga6b23d074568294f4d9e06625b0a0ca7c)

####  std::string DataBlock<a name="group___properties_1ga7913507dc093d5bb1d82d49947f89387"></a>

Блок данных

Блок данных, передаваемый ККМ в результате вызова метода [GetData](Methods#group___base_methods_1ga5c4e6bdc276abc65fb1c077f08fd0202). 
Длина блока данных 32 байта (символа).

Модифицируется методами: [GetData](Methods#group___base_methods_1ga5c4e6bdc276abc65fb1c077f08fd0202)

Методы доступа: [Get_DataBlock](Getters_Setters#group___properties_1gac08e329409d6e5bb3501167c8032c430)

####  int DataBlockNumber<a name="group___properties_1gacc89be6ef19ff11f31fff204cb2509f9"></a> 

Номер блока данных

Количество блоков данных в данном внутреннем устройстве ККМ или номер блока данных, который выдаётся по вызову метода [GetData](Methods#group___base_methods_1ga5c4e6bdc276abc65fb1c077f08fd0202).

Модифицируется методами: [GetData](Methods#group___base_methods_1ga5c4e6bdc276abc65fb1c077f08fd0202)

Методы доступа: [Get_DataBlockNumber](Getters_Setters#group___properties_1ga6369f118177fdff272045d86a719a70f)

####  int DataLength<a name="group___properties_1ga4c03c2fe55abd4add6e08a32124620ce"></a>

Длина данных

Длина данных запрашиваемого фискального документа.

Методы доступа: [Get_DataLength](Getters_Setters#group___properties_1ga3e3bc6128088ab692fd9b034b087bb5d), [Set_DataLength](Getters_Setters#group___properties_1ga210265ba1a6220e1e768d0bfdc0d921b)

Модифицируется методами: [FNRequestFiscalDocumentTLV](Methods#group___base_methods_1ga6bb9bb446177afec0269f5835cbcd919)

#### std::time_t Date<a name="group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff"></a>

Внутренняя дата ККМ

В зависимости от метода может быть датой внутреннего времени ККМ, датой фискализации (перерегистрации) и т.д. (см. описание методов).

Используется методами: [ConfirmDate](Methods#group___base_methods_1ga8bd2df0f81dea3ff16235b171bd3f31d), [SetDate](Methods#group___base_methods_1ga59644319c51901ae94b43712c163f024)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetLastFMRecordDate](Methods#group___base_methods_1ga9f6aafc407213c9ea3f282f47eabac58), [Fiscalization](Methods#group___base_methods_1ga782341fd90da3bbd1eab920a3b288e5e), [GetFiscalizationParameters](Methods#group___base_methods_1gaea0f85e87da3d497040b42d3b973e6aa), [FNBuildCalculationStateReport](Methods#group___base_methods_1gaa3146b4324fe3ec4a86631838896e234), [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b), [FNGetExpirationTime](Methods#group___base_methods_1ga0a06ef026f668f2f3730024aa5c46d0e), [FNGetFiscalizationResult](Methods#group___base_methods_1ga537b79f46b795e8b77a41d85c669f45a), [FNGetInfoExchangeStatus](Methods#group___base_methods_1gae08201b0bfd846525bf5e2153dfc097a), [FNGetOFDTicketByDocNumber](Methods#group___base_methods_1gaf52a8047a08dcb827583fcb95cd4f112), [FNGetStatus](Methods#group___base_methods_1ga418dd0cce3e90b2749015b64a0375bb9).

Методы доступа: [Get_Date](Getters_Setters#group___properties_1ga3d543bcffe6d1e5828115833a488f1d3), [Set_Date](Getters_Setters#group___properties_1ga1e70be4a773728917abb85496de78ff2)

#### std::time_t Date2<a name="group___properties_1ga7b6e8b75b8e4dc66cfdd77f2a128f1a1"></a>

Дата2.

Дата первого неподтвержденного документа.

Методы доступа: [Get_Date2](Getters_Setters#group___properties_1gac3fbb39ee5205c9d1b2f80f44699fe48), [Set_Date2](Getters_Setters#group___properties_1ga72113a742fd262ff8da546056fe8708e)

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b)

####  bool DelayedPrint<a name="group___properties_1gab17493ec9f1255323f90696b3ef83a79"></a> 

Отложенная печать

Если данный флаг установлен при печати строки, линии или графики внутри чека, то печать соответствующего элемента будет производиться после окончания печати чека. Вне чека при установленном флаге DelayedPrint печать производиться не будет.

для моделей, поддерживаемых отложенную печать

Используется методами: [PrintString](Methods#group___base_methods_1ga0d640642449312dabb64a9387d69b062), [PrintStringWithFont](Methods#group___base_methods_1gac5e40ec05a7e39f02513805a6f7ca0e6), [PrintWideString](Methods#group___base_methods_1ga725eaca6dddeb76eb900288ddde19cb4)

Методы доступа: [Get_DelayedPrint](Getters_Setters#group___properties_1gab8b2ed781ac640e8df5a37a121aa2d14), [Set_DelayedPrint](Getters_Setters#group___properties_1ga26ecb021e3522cbce290ca9e13f0c9a9)

####  int Department<a name="group___properties_1ga25e8f3455a02458e60cbd624000c751b"></a>

Номер отдела (секции)

Диапазон значений: 0…16.

Используется методами: [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f), [Buy](Methods#group___base_methods_1ga52404824a9fcd8b525b5ebeb64101310), [ReturnSale](Methods#group___base_methods_1ga45e2bebe8f9b98a46ce2e00654eb9419), [ReturnBuy](Methods#group___base_methods_1ga51e4d054109f48098fa6547867a1868e)

Методы доступа: [Get_Department](Getters_Setters#group___properties_1ga8cb6046c23c2dc6d2830e180b697d7ef), [Set_Department](Getters_Setters#group___properties_1ga306ceda9b246050b9a6c04e3a3dc38d4)

####  int DeviceCode<a name="group___properties_1gad7c51d2b274bf1494a0d60720ac94d10"></a> 

Код устройства

Свойство содержит код внутреннего устройства ККМ.

Код  |Устройство
--------- | ---------
0  |Стационарная проверка ФП
1  |Накопитель ФП1
2  |Накопитель ФП2
3  |Часы
4  |Энергонезависимая память
5  |Процессор ФП
6  |Память программ ККМ
7  |Оперативная память ККМ
8  |Образ файловой системы
9  |Образ uLinux
10  |Исполняемый файл ПО
134  |Память программ КЯ

Используется методами: [DampRequest](Methods#group___base_methods_1gad4c9f5c93336300f13f8088da041bd6f)

Модифицируется методами: [GetData](Methods#group___base_methods_1ga5c4e6bdc276abc65fb1c077f08fd0202)

Методы доступа: [Get_DeviceCode](Getters_Setters#group___properties_1ga2fc6af574c6c664b8747aedf6797653c), [Set_DeviceCode](Getters_Setters#group___properties_1ga24733b3aa66fbf40356d6802000a46a7)

####  std::string DeviceCodeDescription<a name="group___properties_1gac11c8c2af183bd1fc41730ce208a908a"></a>

Описание устройства

Свойство содержит строку с описанием кода внутреннего устройства ККМ (см. описание свойства [DeviceCode](#group___properties_1gad7c51d2b274bf1494a0d60720ac94d10)).

Модифицируется методами: [GetData](Methods#group___base_methods_1ga5c4e6bdc276abc65fb1c077f08fd0202)

Методы доступа: [Get_DeviceCodeDescription](Getters_Setters#group___properties_1gaf5d18dfe7f574936c985e9f7b525fc93)

#### int DeviceFunctionNumber<a name="group___properties_1ga4463bf93339a1df07a4c3d096071151d"></a> 

Номер функции устройства

Методы доступа:[Get_DeviceFunctionNumber](Getters_Setters#group___properties_1gade63420300e0c7297d5a86ba25c3a2d3), [Set_DeviceFunctionNumber](Getters_Setters#group___properties_1gac0d13ef256ba86563422bf706a98028b)

Используется методами:[SetDeviceFunction](Methods_programming#group___programming_1gad38c0338a5f5b00ead549886180a122f), [GetDeviceFunction](Methods_programming#group___programming_1gab37e3173f41c4b596e4ea4468749f5bb)

####  std::string DigitalSign<a name="group___properties_1ga8de7cd22e91402260155f7fff1c936bb"></a> 

Цифровая подпись лицензии

Методы доступа:[Get_DigitalSign](Getters_Setters#group___properties_1ga4ae31a6447f8c5e20bece009f6c49ab3), [Set_DigitalSign](Getters_Setters#group___properties_1ga1ca6df9458f143445768c29ba90e0dde)

Используется методами:[WriteFeatureLicenses](Methods#group___base_methods_1gab0c71eb95f9b1a5625eaa8b52d879711)

####  double DiscountOnCheck<a name="group___properties_1ga72dd817a0379223b6386aab0a6f31154"></a> 

Скидка на чек

Диапазон значений: 0…99,99.

Методы доступа: [Get_DiscountOnCheck](Getters_Setters#group___properties_1ga57622799e2c863c6485ee19dfc7c09f4), [Set_DiscountOnCheck](Getters_Setters#group___properties_1gaad12a7d1c331d0114fd0f5c279ceb1fd)

Используется методами: [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

####  int DocumentCount<a name="group___properties_1gaf0473f99633d93f45b98a0ea09440ac5"></a>

Количество документов

Методы доступа: [Get_DocumentCount](Getters_Setters#group___properties_1gaa900597ef7572d937815aea680fc61c4), [Set_DocumentCount](Getters_Setters#group___properties_1gaf1cac8bcf6feecea6501ae07fa8d7488)

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b), [FNBuildCalculationStateReport](Methods#group___base_methods_1gaa3146b4324fe3ec4a86631838896e234)

####  std::string DocumentName<a name="group___properties_1ga23255d12354d740aa5950ae7c319ccaf"></a> 

Наименование документа

Наименование документа – строка символов в кодировке WIN1251, печатаемых в заголовке документа при вызове метода [PrintDocumentTitle](Methods#group___base_methods_1ga9fcb7d797dd03a9bcdd1a8d091fe9c3b). 
Длина строки не более 30 символов.

Методы доступа: [Get_DocumentName](Getters_Setters#group___properties_1ga96b067b07bf264b2598318957440670f), [Set_DocumentName](Getters_Setters#group___properties_1gaa502e2b1705ccf0c89d6501e94bc2198)

Используется методами: [PrintDocumentTitle](Methods#group___base_methods_1ga9fcb7d797dd03a9bcdd1a8d091fe9c3b)

####  uint32_t DocumentNumber<a name="group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59"></a>

Номер документа

Диапазон значений: 1…9999.

Методы доступа: [Get_DocumentNumber](Getters_Setters#group___properties_1ga674daac6e3bcfd4e58bf1deac1dd47cb), [Set_DocumentNumber](Getters_Setters#group___properties_1ga37ea1a8795e25dd795dd424ffe14d71a)

Используется методами: [PrintDocumentTitle](Methods#group___base_methods_1ga9fcb7d797dd03a9bcdd1a8d091fe9c3b),[FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b),[FNGetOFDTicketByDocNumber](Methods#group___base_methods_1gaf52a8047a08dcb827583fcb95cd4f112),[FNRequestFiscalDocumentTLV](Methods#group___base_methods_1ga6bb9bb446177afec0269f5835cbcd919)

Модифицируется методами: [FNGetStatus](Methods#group___base_methods_1ga418dd0cce3e90b2749015b64a0375bb9),[FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b),[FNBuildCalculationStateReport](Methods#group___base_methods_1gaa3146b4324fe3ec4a86631838896e234),[FNBuildCorrectionReceipt](Methods#group___base_methods_1ga83d6f56e4721143936f519bdd66e900c), [FNBuildRegistrationReport](Methods#group___base_methods_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2),[FNGetInfoExchangeStatus](Methods#group___base_methods_1gae08201b0bfd846525bf5e2153dfc097a),[FNGetOFDTicketByDocNumber](Methods#group___base_methods_1gaf52a8047a08dcb827583fcb95cd4f112), [FNGetUnconfirmedDocCount](Methods#group___base_methods_1ga5e95b6c58af2ab883e3cda7e4423219c),[FNBuildReregistrationReport](Methods#group___base_methods_1ga7a7bcd34b156c9fa1cf785b7cf1a4f02),[FNGetFiscalizationResult](Methods#group___base_methods_1ga537b79f46b795e8b77a41d85c669f45a), [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b), [FNOpenSession](Methods#group___base_methods_1ga1ace1270f87bd2364e6727901daea519)

####  int DocumentType<a name="group___properties_1gaac0bfa8c1cdea3a5e9d44e58793663f8"></a> 

Тип документа ФН

Допустимые значения:

* 1 – Отчёт о регистрации

* 2 – Отчёт об открытии смены

* 3 – Кассовый чек

* 4 – БСО

* 5 – Отчёт о закрытии смены

* 6 – Отчёт о закрытии фискального накопителя

* 7 – Подтверждение оператора

* 11 – Отчет об изменении параметров регистрации

* 21 – Отчет о состоянии расчетов

* 31 – Кассовый чек коррекции

* 41 – Бланк строгой отчетности коррекции

Методы доступа: [Get_DocumentType](Getters_Setters#group___properties_1gaf7b271188985e2e733746d19bdc45634), [Set_DocumentType](Getters_Setters#group___properties_1ga420f4699f6b969d4ff795cbf2e1ec148)

Модифицируется методами: [FNRequestFiscalDocumentTLV](Methods#group___base_methods_1ga6bb9bb446177afec0269f5835cbcd919), [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b)

####  int DrawerNumber<a name="group___properties_1ga60505541a005fef9ad90538f7518fbf0"></a>

Номер денежного ящика

Диапазон значений: 0 и 1.

Методы доступа: [Get_DrawerNumber](Getters_Setters#group___properties_1ga4f5b2ac3254320f84677941e128f13eb), [Set_DrawerNumber](Getters_Setters#group___properties_1ga9f7fbd898f65ae03f9e0418f3322034c)

Используется методами: [OpenDrawer](Methods#group___base_methods_1ga6154abb8ebc47e8ff5d0c0e29d81c7ef)

####  uint32_t DriverBuild<a name="group___properties_1ga366d41d32ab633cfce9647f20fae4329"></a> 

Номер сборки драйвера

Методы доступа: [Get_DriverBuild](Getters_Setters#group___properties_1gaf80fe8dae53dd8e1bc3914fb7549232c)

####  uint32_t DriverMajorVersion<a name="group___properties_1ga3c4f9b1de78faac33085d5f8c4b0474d"></a> 

Номер версии драйвера

Методы доступа: [Get_DriverMajorVersion](Getters_Setters#group___properties_1gab55463fd7b8baf9015f0296e1c2b1651)

####  uint32_t DriverMinorVersion<a name="group___properties_1ga717cd7238f161106cf646cce3edbc2ad"></a> 

Номер подверсии драйвера

Методы доступа: [Get_DriverMinorVersion](Getters_Setters#group___properties_1ga4fb8b649daa3adebfb899ac10c815305)

####  uint32_t DriverRelease<a name="group___properties_1ga717ba5bca4329ef4aa650f65d55b7025"></a> 

Номер релиза драйвера

Методы доступа: [Get_DriverRelease](Getters_Setters#group___properties_1gac12f5d9cd48368deb9bbb9e22a2b35ab)

####  std::string DriverVersion<a name="group___properties_1ga783a5ab5a8ab2677de7b6e8e3a1c0bdf"></a> 

Версия драйвера

Cтрока с версией драйвера.

Методы доступа: [Get_DriverVersion](Getters_Setters#group___properties_1ga9141f655989364d6c71a44274ec1b255)

####  int ECRAdvancedMode<a name="group___properties_1ga9260d083cef522c0fdf65497048473ff"></a>

Подрежим ККМ

Одно из подсостояний ККМ, в котором она может находиться. Подрежимы предназначены для корректного завершения операций при печати документов в случае нештатных ситуаций, таких как обрыв чековой ленты или ленты операционного журнала, выключение питания во время печати документа. Переход от подрежима к подрежиму производится автоматически при вызове того или иного метода.Номера и назначение подрежимов:

Подрежим ККМ|Описание подрежима ККМ
--------- | ---------
0|Бумага есть – ККТ не в фазе печати операции – может принимать от хоста команды, связанные с печатью на той ленте, датчик которой сообщает о наличии бумаги.
1|Пассивное отсутствие бумаги – ККМ не в фазе печати операции – не принимает от хоста команды, связанные с печатью на том ленте, датчик которой сообщает об отсутствии бумаги.
2|Активное отсутствие бумаги – ККМ в фазе печати операции – принимает только команды, не связанные с печатью. Переход из этого подрежима только в подрежим 3.
3|После активного отсутствия бумаги – ККМ ждет команду продолжения печати. Кроме этого принимает команды, не связанные с печатью.
4|Фаза печати операции длинного отчета (полные фискальные отчеты, полные отчеты ЭКЛЗ, печать контрольных лент из ЭКЛЗ) – ККМ не принимает от хоста команды, связанные с печатью, кроме команды прерывания печати.
5|Фаза печати операции – ККМ не принимает от хоста команды, связанные с печатью.

Методы доступа: [Get_ECRAdvancedMode](Getters_Setters#group___properties_1ga99f99c3f06fb29500f339f8169ddf1b3)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  std::string ECRAdvancedModeDescription<a name="group___properties_1ga17875ec96538b23f04dcfeca47883b92"></a> 

Описание подрежима ККМ

Свойство содержит строку с описанием на русском языке подрежима ККМ (см. столбец «Описание подрежима ККМ» в описании свойства [ECRAdvancedMode](#group___properties_1ga9260d083cef522c0fdf65497048473ff))

Методы доступа: [Get_ECRAdvancedModeDescription](Getters_Setters#group___properties_1ga069d25ea07100e0ccca087e8a01710da)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  int ECRBuild<a name="group___properties_1ga99e625264f8e5635c85729e3c8ddbf21"></a> 

Номер сборки ПО ККМ

Диапазон значений: 0..65535.

Методы доступа: [Get_ECRBuild](Getters_Setters#group___properties_1ga1506738ed211de12879c5412e3d3be8e)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  int ECRFlags<a name="group___properties_1gae257f21d2b3aa04fc3c4933356c0a06d"></a>

Флаги ККМ

Признаки (флаги) ККМ. Раскладывается в следующее битовое поле: [JournalRibbonIsPresent](#group___properties_1gaff74dbdff4aa2bb8c4d8b09304f1c5de), [ReceiptRibbonIsPresent](#group___properties_1ga1049c26016c17173e49cd96ffa175418) , [SlipDocumentIsPresent](#group___properties_1ga64edbded5f00be83bcb2df674966ad4d), [SlipDocumentIsMoving](#group___properties_1ga3bc36beefe338b84037d611151520c58), [PointPosition](#group___properties_1gad35ce9a101ce8cabc9054214d8b7ca54), [EKLZIsPresent](#group___properties_1ga1e89a55941f34ac8e05dbbae2c1990d9), [JournalRibbonOpticalSensor](#group___properties_1gafaa185f720ddeebb06b3b7a9eb759090), [ReceiptRibbonOpticalSensor](#group___properties_1gaa2f3c364e88edc530831a57127aa26bf), [JournalRibbonLever](#group___properties_1ga2e8b5bd876fd4754bb1b4dd6051872f7), [ReceiptRibbonLever](#group___properties_1gaca0f56870b04ec1d07c17bec2ebefaec), [LidPositionSensor](#group___properties_1ga51bd1861090b0ecfff029e0038d0e544), [IsDrawerOpen](#group___properties_1ga29b96e6485d097cf49bf1a09c2d67816), [IsPrinterRightSensorFailure](#group___properties_1gaa2db88a07f2a924e56537180d7a928f2), [IsPrinterLeftSensorFailure](#group___properties_1ga44df969fd301a1fb54da3a8201c62b5a), [IsEKLZOverflow](#group___properties_1gac6f00807c1765d454afef247268219de), [QuantityPointPosition](#group___properties_1ga8c4ec802038c1c3f6736029e0528a4ab).

Методы доступа: [Get_ECRFlags](Getters_Setters#group___properties_1ga05e14863b5721f155c0f95f79483a893)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  int ECRMode<a name="group___properties_1ga0f80872fbeb283d084a49f389865a98e"></a>

Режим ККМ

Режим ККМ – одно из состояний ККМ, в котором она может находиться. Переход от режима к режиму производится автоматически при вызове того или иного метода

Номер режима  |Описание режима
--------- | ---------
0  |Принтер в рабочем режиме
1  |Выдача данных
2  |Открытая смена, 24 часа не кончились
3  |Открытая смена, 24 часа кончились
4  |Закрытая смена
5  |Блокировка по неправильному паролю налогового инспектора
6  |Ожидание подтверждения ввода даты
7  |Разрешение изменения положения десятичной точки
8  |Открытый документ
9  |Режим разрешения технологического обнуления
10  |Тестовый прогон
11  |Печать полного фискального отчета
12  |Печать длинного отчета ЭКЛЗ
13  |Работа с фискальным подкладным документом
14  |Печать подкладного документа
15  |Фискальный подкладной документ сформирован

Методы доступа: [Get_ECRMode](Getters_Setters#group___properties_1gaff3622866c880d588196848cada60642)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  int ECRMode8Status<a name="group___properties_1ga70a3383d7c63181fb9e91029fdf60409"></a> 

Статус 8 режима

Находясь в режиме 8, ККМ может быть в одном из состояний:

* 0 - Открыт чек продажи

* 1 - Открыт чек покупки

* 2 - Открыт чек возврата продажи

* 3 - Открыт чек возврата покупки Методы доступа: [Get_ECRMode8Status](Getters_Setters#group___properties_1ga6c210132ff97092ed4fc120a78a13741)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  std::string ECRModeDescription<a name="group___properties_1gaefbe4cd3b875c58e2982de54924346aa"></a>

Описание режима ККМ

Свойство содержит строку с описанием на русском языке режима ККМ

Методы доступа: [Get_ECRModeDescription](Getters_Setters#group___properties_1ga08b1dd0af69039990486812939a38931)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  int ECRModeStatus<a name="group___properties_1gaf1b7ecb28d5d6b089af38e456df944e9"></a> 

Статус режима

Свойство содержит номер статуса текущего режима ККМ. Может использоваться вместо свойства [ECRMode8Status](#group___properties_1ga70a3383d7c63181fb9e91029fdf60409), так как является его «расширенной» версией для описания статуса не только 8-го режима, но и всех остальных Находясь в режимах 8, 13 и 14, ККМ может быть в одном из состояний: 
Статус режима|Режим 8|Режим 13|Режим 14
--------- | --------- | --------- | ---------
0|Открыт документ продажи|Открыт фискальный подкладной документ продажи|Ожидание загрузки ПД
1|Открыт документ покупки|Открыт фискальный подкладной документ покупки|Загрузка и позиционирование ПД
2|Открыт документ возврата продажи|Открыт фискальный подкладной документ возврата продажи|Позиционирование ПД
3|Открыт документ возврата покупки|Открыт фискальный подкладной документ возврата покупки|Печать ПД
4|–|–|Печать ПД закончена
5|–|–|Выброс ПД
6|–|–|Ожидание извлечения ПД

Методы доступа: [Get_ECRModeStatus](Getters_Setters#group___properties_1ga6cdf25a790de9f443789685aad0ffdf4)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

#### std::time_t ECRSoftDate<a name="group___properties_1ga119909c2ac02f50778e91f05f2e65da6"></a>

Дата ПО ККМ

Дата внутреннего программного обеспечения ККМ.

Методы доступа: [Get_ECRSoftDate](Getters_Setters#group___properties_1ga96819336ee06b61214b0e9f484b41ca7)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  std::string ECRSoftVersion<a name="group___properties_1gaf3f5e419754f0cfd62356858cedb8fdd"></a> 

Версия ПО ККТ

Версия внутреннего программного обеспечения ККМ.

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

Методы доступа: [Get_ECRSoftVersion](Getters_Setters#group___properties_1ga8220b21bcb9cd8d7572e1665d9244ad5)

####  bool EKLZIsPresent<a name="group___properties_1ga1e89a55941f34ac8e05dbbae2c1990d9"></a> 

ЭКЛЗ есть

Методы доступа: [Get_EKLZIsPresent](Getters_Setters#group___properties_1ga1ce9aa5c6b41f9b68fd19c1793b36218)

Признак наличия в ККМ ЭКЛЗ. 
FALSE – ЭКЛЗ нет, TRUE – ЭКЛЗ есть.

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  int EKLZResultCode<a name="group___properties_1ga27d0169261e3e22cf81dda5233645c4b"></a> 

Код ошибки ЭКЛЗ

Свойство содержит код ошибки, возвращаемый ЭКЛЗ в результате выполнения последней операции. Если ошибки не произошло, то значение данного свойства устанавливается в 0 (Ошибок нет).

Модифицируется методами: [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

Методы доступа: [Get_EKLZResultCode](Getters_Setters#group___properties_1gaf5add2ea532a76920e942e788a651682), [Set_EKLZResultCode](Getters_Setters#group___properties_1gac0223fb00288815ada2a0a4504419ea8)

####  std::string EmailAddress<a name="group___properties_1gaa347e8c6af4cba7c29bc0758c368e9fe"></a>  

Еmail отправителя

Значение тэга 1117 "адрес электронной почты отправителя чека"

Методы доступа: [Get_EmailAddress](Getters_Setters#group___properties_1ga9651d79cb741851333c9c59fa1264f95), [Set_EmailAddress](Getters_Setters#group___properties_1gab5425a5c7f4871ed9bc222a15f727c1a)

Используется методами:[FNSendSenderEmail](Methods#group___base_methods_1ga4811f6543294e64cbe66aaef1c3a1b66)

####  int ErrorCode<a name="group___properties_1ga5ff36a24ca4cf258b1a3a7648fe28122"></a>

Код ошибки

Используется методами:

* [ReadErrorDescription](Methods#group___base_methods_1gada470d1804bdd31e21318258c21837c9)

Методы доступа: [Get_ErrorCode](Getters_Setters#group___properties_1gaff254f0415426e1784bea4e0eef7e382), [Set_ErrorCode](Getters_Setters#group___properties_1ga7fdb53961aa3fcb22382148faa45f256)

####  std::string ErrorDescription<a name="group___properties_1gae91f853b77baf093a8ebdfa0b4f9e88c"></a> 

Описание ошибки

Используется методами:

* [ReadErrorDescription](Methods#group___base_methods_1gada470d1804bdd31e21318258c21837c9)

Методы доступа: [Get_ErrorDescription](Getters_Setters#group___properties_1gaf39d8383c0a4777999135bc51079693c)

####  std::string FieldName<a name="group___properties_1gaee098ac349bfb2adfeb404151f7906e8"></a> 

Название поля

Наименование поля внутренней таблицы настроек ККМ – строка символов в кодировке WIN1251.

Модифицируется методами: [GetFieldStruct](Methods#group___base_methods_1ga972c0449b7ae038a540f1b4ac7b77887)

Методы доступа: [Get_FieldName](Getters_Setters#group___properties_1gaf506087174e13275dc3c5756629b0952)

####  int FieldNumber<a name="group___properties_1ga4cb689bda2268d0f61303793ed83d373"></a> 

Номер поля

Номер поля (количество полей) внутренней таблицы настроек ККМ.

Диапазон значений: 1…255.

Модифицируется методами: [GetTableStruct](Methods#group___base_methods_1ga13f81d22b3c18b32d548884355cf1c51)

Используется методами: [GetFieldStruct](Methods#group___base_methods_1ga972c0449b7ae038a540f1b4ac7b77887), [ReadTable](Methods#group___base_methods_1ga892e4751efdb0742f50ffa2482f60729), [WriteTable](Methods#group___base_methods_1ga83df009f846e41e399a47f4e2c843a97)

Методы доступа: [Get_FieldNumber](Getters_Setters#group___properties_1ga86d1012c3be95b1d8de50626a2f9b271), [Set_FieldNumber](Getters_Setters#group___properties_1ga65312d7ee26aef6d081b92b3f51b5063)

####  int FieldSize<a name="group___properties_1ga7e3f157d28349bac5cdcfb5851610de3"></a> 

Размер поля

Размер поля внутренней таблицы настроек ККМ в байтах.

Диапазон значений: 1…255.

Модифицируется методами: [GetFieldStruct](Methods#group___base_methods_1ga972c0449b7ae038a540f1b4ac7b77887)

Методы доступа: [Get_FieldSize](Getters_Setters#group___properties_1ga7d5abfad16076d656c5fffdf9e8757ad)

####  bool FieldType<a name="group___properties_1gac4606d6530ecebd5a3ef1ce16b195a37"></a> 

Тип поля

Признак типа поля внутренней таблицы настроек ККМ. 
Если значение свойства TRUE, то тип поля – CHAR (строка), если FALSE, то тип поля – BIN (числовое).

Модифицируется методами: [GetFieldStruct](Methods#group___base_methods_1ga972c0449b7ae038a540f1b4ac7b77887)

Методы доступа: [Get_FieldType](Getters_Setters#group___properties_1ga2549c3e7ee9675604db8796856a4ae50)

####  std::string FileName<a name="group___properties_1gad386d85fb8b46c18bdf5625d110152bb"></a>

Имя файла

Имя файла с изображением в формате «BMP»

Используется методом: [LoadImage](Methods#group___base_methods_1gad0d6f3a68c245eb2f2344538ccf9e11b)

Методы доступа: [Get_FileName](Getters_Setters#group___properties_1ga281d9f18150ae328d4deafde85b59271), [Set_FileName](Getters_Setters#group___properties_1ga599c25d0cee4c42e41b97cdd01b00579)

#### [TFinishDocumentMode](#classclassic__interface_1aa52a121fdefdf3090ece9c6c5c5813c2) FinishDocumentMode<a name="group___properties_1ga01a900ae13f1fdd3c6ad2d5c9f594e9a"></a> 

Режим завершения документа

Методы доступа: [Get_FinishDocumentMode](Getters_Setters#group___properties_1ga44359aae50549b74fd381e07e59ed44f), [Set_FinishDocumentMode](Getters_Setters#group___properties_1ga2849b101bbae0dc19dcbda63d1b656d9)

Используется методом: [FinishDocument](Methods#group___base_methods_1ga939fe9741bae4603fb126abf9399b314)

####  int FirstLineNumber<a name="group___properties_1ga30273c8603305862c127c17416f34917"></a>  

Номер первой линии

При печати на чеке изображения в свойстве указывается номер строки пикселей данного изображения, загружённого в ККТ. Эта строка будет первой в диапазоне печатаемых на чеке строк пикселей хранимого в принтере изображения.

Методы доступа: [Get_FirstLineNumber](Getters_Setters#group___properties_1ga31bab40a1765503b81210e3392390df4), [Set_FirstLineNumber](Getters_Setters#group___properties_1ga66b10fe5e5184adf5b1fc329e041f7b0)

Используется методами:Draw, DrawEx

Модифицируется методами: [LoadImage](Methods#group___base_methods_1gad0d6f3a68c245eb2f2344538ccf9e11b)

#### std::time_t FirstSessionDate<a name="group___properties_1ga72e84737db283fbd9ccd3b39f92b1345"></a> 

Дата первой смены

Дата первой закрытой смены при запросе диапазона дат и смен или стартовая дата при вызове отчетов ККМ.

Методы доступа: [Get_FirstSessionDate](Getters_Setters#group___properties_1ga3cddc5a78a87ce4384c677d19ec88535), [Set_FirstSessionDate](Getters_Setters#group___properties_1gaf00721ff1e775919b41d8785db919d22)

Используется методами: [FiscalReportForDatesRange](Methods#group___base_methods_1ga15d918a807462c245523cd4fde3e8888), [FiscalReportForSessionRange](Methods#group___base_methods_1ga0f1269bde4be8e69c1c9c2638564bcea).

Модифицируется методами: [GetRangeDatesAndSessions](Methods#group___base_methods_1ga155d1568b0847c96d2f4a4e2b1bfa51b), [FiscalReportForDatesRange](Methods#group___base_methods_1ga15d918a807462c245523cd4fde3e8888), [FiscalReportForSessionRange](Methods#group___base_methods_1ga0f1269bde4be8e69c1c9c2638564bcea).

####  int FirstSessionNumber<a name="group___properties_1gaaf6a0033038909ddbef52c00ab5b1b2c"></a> 

Номер первой смены

Номер первой закрытой смены при запросе диапазона дат и смен или стартовая смена при вызове отчетов ККМ.

Методы доступа: [Get_FirstSessionNumber](Getters_Setters#group___properties_1ga99f0da1f8c9fc9824b3189e6acdcf18c), [Set_FirstSessionNumber](Getters_Setters#group___properties_1gaa007deb8a1eb88f3932be6edb0a67d20)

Используется методами: [FiscalReportForSessionRange](Methods#group___base_methods_1ga0f1269bde4be8e69c1c9c2638564bcea).

Модифицируется методами: [GetRangeDatesAndSessions](Methods#group___base_methods_1ga155d1568b0847c96d2f4a4e2b1bfa51b), [FiscalReportForDatesRange](Methods#group___base_methods_1ga15d918a807462c245523cd4fde3e8888), [FiscalReportForSessionRange](Methods#group___base_methods_1ga0f1269bde4be8e69c1c9c2638564bcea).

####  uint32_t FiscalSign<a name="group___properties_1ga13904644ef4bed7bb13650de7e453896"></a> 

Фискальный признак.

Фискальный признак – часть имитовставки по ГОСТ 28147-89, вычисленной на данные фискального документа.

Методы доступа: [Get_FiscalSign](Getters_Setters#group___properties_1ga159ef9c01cee6402b9f51d40d780862b), [Set_FiscalSign](Getters_Setters#group___properties_1gac146ceeeb3ad2fda6775796d8b3dc7a6)

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b),[FNBuildCalculationStateReport](Methods#group___base_methods_1gaa3146b4324fe3ec4a86631838896e234),[FNBuildCorrectionReceipt](Methods#group___base_methods_1ga83d6f56e4721143936f519bdd66e900c), [FNBuildRegistrationReport](Methods#group___base_methods_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2), [FNBuildReregistrationReport](Methods#group___base_methods_1ga7a7bcd34b156c9fa1cf785b7cf1a4f02), [FNGetFiscalizationResult](Methods#group___base_methods_1ga537b79f46b795e8b77a41d85c669f45a), [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b), [FNOpenSession](Methods#group___base_methods_1ga1ace1270f87bd2364e6727901daea519)

####  std::string FiscalSignAsString<a name="group___properties_1ga26eabd86b4ca8d1d04fb94731d661803"></a>  

Фискальный признак документа в виде строки

Методы доступа: [Get_FiscalSignAsString](Getters_Setters#group___properties_1ga2a1e449622561459f3196d473e1c8f6a)

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b),[FNBuildCalculationStateReport](Methods#group___base_methods_1gaa3146b4324fe3ec4a86631838896e234),[FNBuildCorrectionReceipt](Methods#group___base_methods_1ga83d6f56e4721143936f519bdd66e900c), [FNBuildRegistrationReport](Methods#group___base_methods_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2), [FNBuildReregistrationReport](Methods#group___base_methods_1ga7a7bcd34b156c9fa1cf785b7cf1a4f02), [FNGetFiscalizationResult](Methods#group___base_methods_1ga537b79f46b795e8b77a41d85c669f45a), [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b)

####  std::string FiscalSignOFD<a name="group___properties_1gab4bd3b93b20b2ee14fa58281a139117d"></a> 

Фискальный признак ОФД

Методы доступа: [Get_FiscalSignOFD](Getters_Setters#group___properties_1gab2b7c027a8df06f3deba8a0e78eaddeb), [Set_FiscalSignOFD](Getters_Setters#group___properties_1ga3ccdfa4f3fff3c0cc6ef738d406e5642)

Модифицируется методами: [FNGetOFDTicketByDocNumber](Methods#group___base_methods_1gaf52a8047a08dcb827583fcb95cd4f112)

####  bool FM1IsPresent<a name="group___properties_1ga0239af188b634d2836ddbdf1e569238d"></a> 

ФП1 есть

Признак наличия в ККМ ФП1. 
FALSE – ФП1 нет, TRUE – ФП1 есть.

Методы доступа: [Get_FM1IsPresent](Getters_Setters#group___properties_1ga9cfa88caa7316d89ca415756d6977ecd)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  bool FM2IsPresent<a name="group___properties_1ga70bec8adfda42e498a4c0618930d6f54"></a> 

ФП2 есть

Признак наличия в ККМ ФП2.
FALSE – ФП2 нет, TRUE – ФП2 есть.

Методы доступа: [Get_FM2IsPresent](Getters_Setters#group___properties_1gaf869fbc1a26762f766e810fb168c1d00)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  int FMBuild<a name="group___properties_1ga519684e7b11b3651f41306ab15a15182"></a>  

Сборка ФП

Диапазон значений: 0…65535.

Номер сборки ПО ФП ККМ.

Методы доступа: [Get_FMBuild](Getters_Setters#group___properties_1ga040cab5d1ecee7894ce1ff3b432588d4)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  int FMFlags<a name="group___properties_1gaaf74416322daf9f53b3a638c48756358"></a>  

Флаги ФП

Признаки (флаги) ФП ККМ. Раскладывается в следующее битовое поле:

№ бита  |значение  |соответствующее свойство
--------- | --------- | ---------
0  |признак наличия ФП 1  |[FM1IsPresent](#group___properties_1ga0239af188b634d2836ddbdf1e569238d)
1  |признак наличия ФП 2  |[FM2IsPresent](#group___properties_1ga70bec8adfda42e498a4c0618930d6f54)
2  |признак введённой лицензии  |[LicenseIsPresent](#group___properties_1ga3b3faeb91c69362caa1e2a639767af4b)
3  |признак переполнения ФП  |[FMOverflow](#group___properties_1ga666512055f658d695f1011a612ad1ed2)
4  |признак пониженного напряжения на батарейке ФП  |[IsBatteryLow](#group___properties_1ga4fd0b50eaff821a521ce2be9bb6c296a)
5  |признак испорченности последней записи ФП  |[IsLastFMRecordCorrupted](#group___properties_1gabb0930fccf6080f105be132b7440183e)
6  |признак того, что последняя запись в ФП испорчена  |[IsFMSessionOpen](#group___properties_1ga051332d00aed8ac0ed056dd59da313ea)
7  |признак того, что 24 часа в ФП истекли  |[IsFM24HoursOver](#group___properties_1ga3c936a6db02dec62493c2f92df3beb2c)

Методы доступа: [Get_FMFlags](Getters_Setters#group___properties_1ga3b37683f24f936d9d601b5cef73bfe86)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  bool FMOverflow<a name="group___properties_1ga666512055f658d695f1011a612ad1ed2"></a>  

Переполнение ФП

Признак переполнения ФП.
FALSE – переполнения ФП нет, TRUE – переполнение ФП.

Методы доступа: [Get_FMOverflow](Getters_Setters#group___properties_1ga3569bbdc98ba3f004b3e6a1bc041ffb3)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  int FMResultCode<a name="group___properties_1ga9e9f1763bd130be5b6a2467c255ac3ce"></a>  

Код ошибки ФП

Свойство содержит код ошибки, возвращаемый ФП в результате выполнения последней операции. Если ошибки не произошло, то значение данного свойства устанавливается в 0 (Ошибок нет).

Методы доступа: [Get_FMResultCode](Getters_Setters#group___properties_1ga02fb4fe02daa63ee3c8b50936cfa8cd6)

Модифицируется методом: [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  std::time_t FMSoftDate<a name="group___properties_1ga311a2f6b050af597b31162679edd076d"></a>  

Дата ПО ФП

Дата внутреннего программного обеспечения ККМ.

Методы доступа: [Get_FMSoftDate](Getters_Setters#group___properties_1ga47f47048504f79c352f259600c6bce40)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  std::string FMSoftVersion<a name="group___properties_1ga66dbd8aebd4b9e25729106e9fdde6e41"></a>  

Версия ПО ФП

Версия внутреннего программного обеспечения ФП ККМ.

Методы доступа: [Get_FMSoftVersion](Getters_Setters#group___properties_1ga737b9f837d89d9afca675c0dc5d28123)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  int FNCurrentDocument<a name="group___properties_1gaff8cbe3832055db6a57b61026fc97164"></a>  

Текущий документ ФН

Диапазон значений:

* 0 – нет открытого документа;

* 1 - Отчёт о регистрации

* 2 – Отчёт об открытии смены;

* 3 – Кассовый чек;

* 4 – БСО;

* 5 – Отчёт о закрытии смены;

* 6 – Отчёт о закрытии фискального накопителя;

* 7 – Подтверждение оператора;

* 11 – Отчет об изменении параметров регистрации;

* 18 – Отчет об изменении параметров регистрации ККТ в связи с заменой ФН;

* 19 – Отчет об изменении параметров регистрации ККТ;

* 20 – Кассовый чек коррекции 15h - БСО коррекции;

* 21 – Отчет о состоянии расчетов;

* 23 – Отчет о текущем состоянии расчетов;

* 31 – Кассовый чек коррекции;

* 41 – Бланк строгой отчетности коррекции.

Методы доступа: [Get_FNCurrentDocument](Getters_Setters#group___properties_1gabe6416f7b5e904f9f9bac4a6ad4b5dac), [Set_FNCurrentDocument](Getters_Setters#group___properties_1ga31649f7ac311d0c48c9eca11cd7d2e5c)

Модифицируется методами: [FNGetStatus](Methods#group___base_methods_1ga418dd0cce3e90b2749015b64a0375bb9)

####  int FNDocumentData<a name="group___properties_1gad5b5c652f08486943e4361a7368c7e67"></a>  

Данные документа ФН

Диапазон значений: 0 – нет данных документа; 1 – получены данные документа.

Методы доступа: [Get_FNDocumentData](Getters_Setters#group___properties_1ga4bf3a2df41f20f35170a71d29ba680b0), [Set_FNDocumentData](Getters_Setters#group___properties_1ga49cf514727b1a65b8e80cad9e82fa3bb)

Модифицируется методами: [FNGetStatus](Methods#group___base_methods_1ga418dd0cce3e90b2749015b64a0375bb9)

####  int FNLifeState<a name="group___properties_1ga542cac64476ec8a6c18a8fc66f751238"></a> 

Состояние жизни ФН

Диапазон значений:

значение  |номер стадии  |название стадии
--------- | --------- | ---------
0x00  |стадия1  |Производственная стадия
0x01  |стадия2  |Готовность к фискализации
0x03  |стадия3  |Фискальный режим
0x07  |стадия4  |Фискальный режим закрыт. Передача фискальных документов в ОФД
0x0F  |стадия5  |Чтение данных из Архива ФН

Методы доступа: [Get_FNLifeState](Getters_Setters#group___properties_1ga35a9c2eecb064cb6d880b9bf23e3b11d), [Set_FNLifeState](Getters_Setters#group___properties_1ga1fabdf522d353c02ea602efbfb7712c4)

Модифицируется методами: [FNGetStatus](Methods#group___base_methods_1ga418dd0cce3e90b2749015b64a0375bb9)

####  int FNSessionState<a name="group___properties_1ga0431a9a398f15b87ebc5be3bfe399783"></a>  

Состояние смены ФН

Диапазон значений: 0 – смена закрыта; 1 – смена открыта.

Методы доступа: [Get_FNSessionState](Getters_Setters#group___properties_1gacf3e1057eb02e71c0d4791daaf8146ad), [Set_FNSessionState](Getters_Setters#group___properties_1ga034a016e3f078dd888d2efd5cae766b7)

Модифицируется методами: [FNGetStatus](Methods#group___base_methods_1ga418dd0cce3e90b2749015b64a0375bb9), [FNGetCurrentSessionParams](Methods#group___base_methods_1gab5f986b429ca1fb4cfe80ba039cd5fcf)

####  int FNSoftType<a name="group___properties_1ga6e04a875c107f886f123ae9e5768c295"></a> 

Тип программного обеспечения ФН

Методы доступа: [Get_FNSoftType](Getters_Setters#group___properties_1ga60f5057f7fd95c55db7744bfeb3a6ced)

Диапазон значений: 0 – отладочная версия; 1 – серийная версия.

Модифицируется методами: [FNGetVersion](Methods#group___base_methods_1ga4373fd58f03c2c8ba6064aed325b8e34)

####  std::string FNSoftVersion<a name="group___properties_1ga6ddd6c8f92b8a13b9656fb683c2cc32d"></a>  

ФН версия

Строка версии программного обеспечения ФН

Методы доступа: [Get_FNSoftVersion](Getters_Setters#group___properties_1gadd2c7d17ded913e24864435aca59de6f), [Set_FNSoftVersion](Getters_Setters#group___properties_1ga115c9b977591714d1813c313946774b7)

Модифицируется методами: [FNGetVersion](Methods#group___base_methods_1ga4373fd58f03c2c8ba6064aed325b8e34)

####  int FNWarningFlags<a name="group___properties_1ga1fae5eee07e5cda77c47e5d681cf181e"></a>  

Флаги предупреждения ФН

Диапазон значений:

* 1 – Срочная замена криптографического сопроцессора (до окончания срока действия 3 дня)

* 2 – Исчерпание ресурса криптографического сопроцессора (до окончания срока действия 30 дней)

* 4 – Переполнение памяти ФН (Архив ФН заполнен на 90 %)

* 8 – Превышено время ожидания ответа ОФД

Методы доступа: [Get_FNWarningFlags](Getters_Setters#group___properties_1ga92765fbb63fd574e08e557970181858a), [Set_FNWarningFlags](Getters_Setters#group___properties_1ga19d2ab51b86c47f8bc7b27e025e9b826)

Модифицируется методами: [FNGetStatus](Methods#group___base_methods_1ga418dd0cce3e90b2749015b64a0375bb9)

####  int FontCount<a name="group___properties_1gad778b2d8a5b80cc261a2a7d98eff8ff1"></a>  

Количество шрифтов

Количество встроенных шрифтов в данной ККМ.

Диапазон значений: 0..255.

Методы доступа: [Get_FontCount](Getters_Setters#group___properties_1ga8421982deaeb2c7294ddec8551cc5f25)

Модифицируется методами: [GetFontMetrics](Methods#group___base_methods_1ga360a44e2d7d29d9db09fc268c5cfe539)

####  int FontType<a name="group___properties_1ga531c8f124e4e5e5d5bdffaa9cbd6db4d"></a>  

Тип шрифта

Тип шрифта (номер шрифта) при печати строки.

Диапазон значений: 0..255.

Используется методами: [PrintStringWithFont](Methods#group___base_methods_1gac5e40ec05a7e39f02513805a6f7ca0e6), [GetFontMetrics](Methods#group___base_methods_1ga360a44e2d7d29d9db09fc268c5cfe539), [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63)

Методы доступа: [Get_FontType](Getters_Setters#group___properties_1ga42b27b9a6ab04bef0e186139eadd6943), [Set_FontType](Getters_Setters#group___properties_1ga8e7083650efd3c1dd7c58f923263d888)

####  int FreeRecordInFM<a name="group___properties_1ga643ec6da2277ff7ecbb80a8dfc9037d4"></a>  

Количество свободных записей в ФП

Количество свободных записей в ФП.

Методы доступа: [Get_FreeRecordInFM](Getters_Setters#group___properties_1gae688cb3e46029780d88075bdb5dd2199)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  int FreeRegistration<a name="group___properties_1ga874f4db4e827ed2dc7f5f810a910ce31"></a>  

Количество оставшихся перерегистраций

Количество оставшихся перерегистраций (фискализаций), которые можно произвести на ККМ.

Диапазон значений: 0..16.

Модифицируется методами: [FNGetExpirationTime](Methods#group___base_methods_1ga0a06ef026f668f2f3730024aa5c46d0e), [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [Fiscalization](Methods#group___base_methods_1ga782341fd90da3bbd1eab920a3b288e5e).

Методы доступа: [Get_FreeRegistration](Getters_Setters#group___properties_1gae76282c6e404e329d0356a4e3930afca)

####  std::string GTIN<a name="group___properties_1gaf0f531376f02c18deeebf4db9df632a6"></a>  

Код маркировки товара

GTIN - Global Trade Item Number

Методы доступа: [Get_GTIN](Getters_Setters#group___properties_1gab42b5d9f67a512ad9b05415ac2ce21e7), [Set_GTIN](Getters_Setters#group___properties_1ga6f4a433f0e58c8e23ac94ee7a16c727a)

Используется методами:FNSendItemCodeData

####  int InfoExchangeStatus<a name="group___properties_1ga5b8b805fccc5bc42a108cdff8805ed3a"></a>  

Статус информационного обмена

Статус информационного обмена. Битовое поле:

* Бит 0 – транспортное соединение установлено

* Бит 1 – есть сообщение для передачи в ОФД

* Бит 2 – ожидание ответного сообщения (квитанции) от ОФД

* Бит 3 – есть команда от ОФД

* Бит 4 – изменились настройки соединения с ОФД

Методы доступа: [Get_InfoExchangeStatus](Getters_Setters#group___properties_1ga95c1f95e47fc6250ed502fa5b5595bf7), [Set_InfoExchangeStatus](Getters_Setters#group___properties_1ga2d12cf35986443b5c54bdb151d01cb6a)

Модифицируется методами: [FNGetInfoExchangeStatus](Methods#group___base_methods_1gae08201b0bfd846525bf5e2153dfc097a)

####  std::string INN<a name="group___properties_1ga6b484429951e9fc28bd16b9cd87776ab"></a>  

ИНН

Текстовый параметр, содержащий идентификационный номер налогоплательщика.

Допустимая длина строки: до 12 символов. Допустимы только символы «0», «1», «2», «3», «4», «5», «6», «7», «8» и «9». Если строка короче 12 символов, то она дополняется символами «0» слева до 12 символов.

Методы доступа: [Get_INN](Getters_Setters#group___properties_1gaccfea503c3810c3bc112286a7f4b832c), [Set_INN](Getters_Setters#group___properties_1ga474ec1f795d34ba79eea3e30a3a8f386)

Используется методами: [FNBuildRegistrationReport](Methods#group___base_methods_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2), [Fiscalization](Methods#group___base_methods_1ga782341fd90da3bbd1eab920a3b288e5e)

Модифицируется методами: [GetFiscalizationParameters](Methods#group___base_methods_1gaea0f85e87da3d497040b42d3b973e6aa), [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b), [FNGetFiscalizationResult](Methods#group___base_methods_1ga537b79f46b795e8b77a41d85c669f45a).

####  std::string IPAddress<a name="group___properties_1ga602f794dea1ade895214d1ab5dd50a2d"></a>  

IP адрес

IP адрес ККТ.

Методы доступа: [Get_IPAddress](Getters_Setters#group___properties_1ga467aebec5e9166ac3830e3192bef9e20), [Set_IPAddress](Getters_Setters#group___properties_1ga60debee22b50576709018deb9be0dfa3)

Используется методами: [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)

####  bool IsBatteryLow<a name="group___properties_1ga4fd0b50eaff821a521ce2be9bb6c296a"></a>  

Низкое напряжение на батарее

Признак напряжения на батарее. TRUE – напряжение пониженное; FALSE – напряжение нормальное.

Методы доступа: [Get_IsBatteryLow](Getters_Setters#group___properties_1gad779baa947bee94ccb239eafd09b51f3)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  bool IsDrawerOpen<a name="group___properties_1ga29b96e6485d097cf49bf1a09c2d67816"></a> 

Денежный ящик открыт

Признак состояния денежного ящика. 
TRUE – денежный ящик открыт; 
FALSE – денежный ящик закрыт.

Методы доступа: [Get_IsDrawerOpen](Getters_Setters#group___properties_1ga7385d9992c5fdb448860e6a0252aa6ce)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool IsEKLZOverflow<a name="group___properties_1gac6f00807c1765d454afef247268219de"></a>  

Переполнение ЭКЛЗ

Признак состояния ЭКЛЗ. 
TRUE – ЭКЛЗ близка к переполнению, FALSE – ЭКЛЗ ещё не близка к переполнению.

Методы доступа: [Get_IsEKLZOverflow](Getters_Setters#group___properties_1gaa7f330f452a2481ae781ab5d71627760)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool IsFM24HoursOver<a name="group___properties_1ga3c936a6db02dec62493c2f92df3beb2c"></a> 

24 часа в ФП кончились

Признак того, что 24 часа в ФП истекли.
TRUE – 24 часа в ФП истекли; FALSE – 24 часа в ФП не истекли.

Методы доступа: [Get_IsFM24HoursOver](Getters_Setters#group___properties_1gaca6e3cf73566c2828485c55763c62041)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  bool IsFMSessionOpen<a name="group___properties_1ga051332d00aed8ac0ed056dd59da313ea"></a>  

Смена в ФП открыта

Признак того, что смена в ФП открыта.
TRUE – смена в ФП открыта; FALSE – смена в ФП закрыта.

Методы доступа: [Get_IsFMSessionOpen](Getters_Setters#group___properties_1ga6bb1a197991bf694e4ed10a8ec3078b7)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  bool IsLastFMRecordCorrupted<a name="group___properties_1gabb0930fccf6080f105be132b7440183e"></a> 

Последняя запись в ФП испорчена

Признак того, что последняя запись в ФП испорчена.
TRUE – последняя запись в ФП испорчена; FALSE – последняя запись в ФП не испорчена.

Методы доступа: [Get_IsLastFMRecordCorrupted](Getters_Setters#group___properties_1gaaa0470576756cb0f6ce63d61309a5ceb)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  bool IsPrinterLeftSensorFailure<a name="group___properties_1ga44df969fd301a1fb54da3a8201c62b5a"></a>  

Отказ левого датчика печатающего механизма

Признак отказа левого датчика печатающего механизма. 
FALSE – отказа датчика нет, TRUE – имеет место отказ датчика.

Методы доступа:#Get_

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool IsPrinterRightSensorFailure<a name="group___properties_1gaa2db88a07f2a924e56537180d7a928f2"></a>  

Отказ правого датчика печатающего механизма

Признак отказа правого датчика печатающего механизма. 
FALSE – отказа датчика нет, TRUE – имеет место отказ датчика.

Методы доступа: [Get_IsPrinterRightSensorFailure](Getters_Setters#group___properties_1gaf9e35f427965cf5ace1417e87ce0d084)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool JournalRibbonIsPresent<a name="group___properties_1gaff74dbdff4aa2bb8c4d8b09304f1c5de"></a>  

Рулон операционного журнала есть

Признак наличия в ККМ рулона операционного журнала. 
FALSE – рулона операционного журнала нет, TRUE – рулон операционного журнала есть.

Методы доступа: [Get_JournalRibbonIsPresent](Getters_Setters#group___properties_1ga7e44b1cc9e81cc52f05bc1cadbfba04e)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool JournalRibbonLever<a name="group___properties_1ga2e8b5bd876fd4754bb1b4dd6051872f7"></a> 

Рычаг термоголовки операционного журнала

Признак положения рычага термоголовки операционного журнала. 
TRUE – рычаг термоголовки операционного журнала поднят; 
FALSE – рычаг термоголовки операционного журнала опущен.

Методы доступа: [Get_JournalRibbonLever](Getters_Setters#group___properties_1ga48a5c84c5604a62a422e623c429957fc)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool JournalRibbonOpticalSensor<a name="group___properties_1gafaa185f720ddeebb06b3b7a9eb759090"></a>  

Оптический датчик операционного журнала

Признак положения рычага термоголовки операционного журнала. 
TRUE – рычаг термоголовки операционного журнала поднят; 
FALSE – рычаг термоголовки операционного журнала опущен.

Методы доступа: [Get_JournalRibbonOpticalSensor](Getters_Setters#group___properties_1ga7ec4cb3f6034462300eaecce32920086)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  std::string KKTRegistrationNumber<a name="group___properties_1ga222bf2fe1ebe04dd720ef0d67671d285"></a>  

Регистрационный номер ККТ

Методы доступа: [Get_KKTRegistrationNumber](Getters_Setters#group___properties_1gafb5fd50d14031919af6b3f60cc96312c), [Set_KKTRegistrationNumber](Getters_Setters#group___properties_1ga1a99280f886ae083832c3f016e200536)

Используется методами: [FNBuildRegistrationReport](Methods#group___base_methods_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2), [FNBuildReregistrationReport](Methods#group___base_methods_1ga7a7bcd34b156c9fa1cf785b7cf1a4f02)

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b), [FNGetFiscalizationResult](Methods#group___base_methods_1ga537b79f46b795e8b77a41d85c669f45a), [FNGetFiscalizationResultByNumber](Methods#group___base_methods_1ga2388c9d8c31864c7b169dc27689aa708).

####  int LastLineNumber<a name="group___properties_1ga744b69023c66e796342399773d14a113"></a> 

Номер последней линии

При печати на чеке изображения в свойстве указывается номер строки пикселей данного изображения, загруженного в ККТ. Эта строка будет последней в диапазоне печатаемых на чеке строк пикселей хранимого в принтере графического изображения.

Методы доступа: [Get_LastLineNumber](Getters_Setters#group___properties_1ga142c186b08eada7951fd42e168b92a92), [Set_LastLineNumber](Getters_Setters#group___properties_1gabad148e9a5bfb1182f538d5a38a75d92)

Используется методами:Draw, DrawEx

Модифицируется методами: [LoadImage](Methods#group___base_methods_1gad0d6f3a68c245eb2f2344538ccf9e11b)

####  std::time_t LastSessionDate<a name="group___properties_1ga0827c6858dc5645a6939c3a037b7ceba"></a>  

Дата последней смены

Дата последней закрытой смены при запросе диапазона дат и смен или завершающая дата при вызове отчетов ККМ.

Методы доступа: [Get_LastSessionDate](Getters_Setters#group___properties_1gaabb6b75c45597e90c1fccdd765555f44), [Set_LastSessionDate](Getters_Setters#group___properties_1ga437a1a6c0d09095d7f65f3ea7933af7e)

Используется методами: [FiscalReportForDatesRange](Methods#group___base_methods_1ga15d918a807462c245523cd4fde3e8888)

Модифицируется методами: [GetRangeDatesAndSessions](Methods#group___base_methods_1ga155d1568b0847c96d2f4a4e2b1bfa51b), [FiscalReportForDatesRange](Methods#group___base_methods_1ga15d918a807462c245523cd4fde3e8888), [FiscalReportForSessionRange](Methods#group___base_methods_1ga0f1269bde4be8e69c1c9c2638564bcea).

####  int LastSessionNumber<a name="group___properties_1ga6a55f42fec0fe611a871c8ec6629e0db"></a> 

Номер последней смены

Номер последней закрытой смены при запросе диапазона дат и смен или завершающая смена при вызове отчетов ККМ.

Методы доступа: [Get_LastSessionNumber](Getters_Setters#group___properties_1ga2d5b45c48307d15120d3c203b0043f40), [Set_LastSessionNumber](Getters_Setters#group___properties_1ga9ac44d74cbc15464b48eeee545c18a59)

Используется методами: [FiscalReportForSessionRange](Methods#group___base_methods_1ga0f1269bde4be8e69c1c9c2638564bcea).

Модифицируется методами: [GetRangeDatesAndSessions](Methods#group___base_methods_1ga155d1568b0847c96d2f4a4e2b1bfa51b), [FiscalReportForDatesRange](Methods#group___base_methods_1ga15d918a807462c245523cd4fde3e8888), [FiscalReportForSessionRange](Methods#group___base_methods_1ga0f1269bde4be8e69c1c9c2638564bcea).

####  std::string License<a name="group___properties_1gac91d0ac1f858504fb2eb207c076ed95b"></a> 

Лицензия

Текстовый параметр, содержащий лицензию.

Допустимая длина строки: до 5 символов. Допустимы только символы «0», «1», «2», «3», «4», «5», «6», «7», «8» и «9».

Методы доступа: [Get_License](Getters_Setters#group___properties_1ga52a924e0a1b6889c3efc0cdb3a0bd802), [Set_License](Getters_Setters#group___properties_1ga77f77bd97d2270a2cf94f554fce41e3d)

Используется методами: [WriteLicense](Methods#group___base_methods_1ga73ff138daa3ff998228b3f09fdf6bd21).

Модифицируется методами: [ReadLicense](Methods#group___base_methods_1ga7ff9ac1e449b278f8c79888b0b8e0e5b).

####  bool LicenseIsPresent<a name="group___properties_1ga3b3faeb91c69362caa1e2a639767af4b"></a>  

Лицензия есть

Признак наличия в ККМ лицензии.
FALSE – лицензия не введена, TRUE – лицензия введена.

Методы доступа: [Get_LicenseIsPresent](Getters_Setters#group___properties_1ga054908e14b840b66eff97b056333df3f)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  bool LidPositionSensor<a name="group___properties_1ga51bd1861090b0ecfff029e0038d0e544"></a> 

Датчик крышки корпуса

Признак положения крышки корпуса. 
TRUE – крышка корпуса не установлена; FALSE – крышка корпуса установлена.

Методы доступа: [Get_LidPositionSensor](Getters_Setters#group___properties_1ga91e27b4773f1c252763269a2bcb02714)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  std::string LineData<a name="group___properties_1ga5bb24c678cca8db303569a2164c605f8"></a> 

Графическая информация

Строка символов, в которую были преобразованы точки некоторой строки графического изображения, записываемого в ККМ (когда используется методами [LoadLineData](Unimplemented-Methods#group___unimplemented_1ga0bd1c880b992c2c7a79a2e6726e94751), [LoadLineDataEx](Unimplemented-Methods#group___unimplemented_1gaf2684f884f889663b3fc5f7d5f15e46c) и [PrintLine](Methods#group___base_methods_1ga822f62333ad62e9e0bc861a12da07f9f)), и строка символов, в которую были преобразованы все точки графического изображения, записываемого в ККМ (в случае метода [WideLoadLineData](Unimplemented-Methods#group___unimplemented_1gafcea40ff13608bb6532f189d6693da45)). Длина строки: для методов [LoadLineData](Unimplemented-Methods#group___unimplemented_1ga0bd1c880b992c2c7a79a2e6726e94751) и [LoadLineDataEx](Unimplemented-Methods#group___unimplemented_1gaf2684f884f889663b3fc5f7d5f15e46c) – 40 символов (каждый символ описывает 8 пикселей); для метода [WideLoadLineData](Unimplemented-Methods#group___unimplemented_1gafcea40ff13608bb6532f189d6693da45) – размер зависит от размера изображения, но не превышает 48 кбайт. Если соответствующий бит «0» – точки нет, если же бит «1» – точка есть.

Методы доступа: [Get_LineData](Getters_Setters#group___properties_1gabe0f946f83ac70ced0973aae8dbe0466), [Set_LineData](Getters_Setters#group___properties_1gad7f7a3f5cc77a700e4f96fc1396964ce)

Используется методами: [LoadLineData](Unimplemented-Methods#group___unimplemented_1ga0bd1c880b992c2c7a79a2e6726e94751), [LoadLineDataEx](Unimplemented-Methods#group___unimplemented_1gaf2684f884f889663b3fc5f7d5f15e46c) , [PrintLine](Methods#group___base_methods_1ga822f62333ad62e9e0bc861a12da07f9f) и [WideLoadLineData](Unimplemented-Methods#group___unimplemented_1gafcea40ff13608bb6532f189d6693da45).

####  std::string LineDataHex<a name="group___properties_1gabdb1e9f5fa20d7d572f0eed25d08d155"></a>  

Графическая информация HEX.

Преобразуем преобразует строку вида "AA BB CC" в двоичные данные и помещает в [LineData](#group___properties_1ga5bb24c678cca8db303569a2164c605f8)

Методы доступа: [Get_LineDataHex](Getters_Setters#group___properties_1gadf9fe2cc76121f9c3b742560d368c7e2), [Set_LineDataHex](Getters_Setters#group___properties_1gafef4a6a65375284f698706aae0be8e6e)

####  int LineNumber<a name="group___properties_1gad0a811b2f409073c515f133a987b4121"></a> 

Номер линии

В случае, когда используется методами [LoadLineData](Unimplemented-Methods#group___unimplemented_1ga0bd1c880b992c2c7a79a2e6726e94751) и [LoadLineDataEx](Unimplemented-Methods#group___unimplemented_1gaf2684f884f889663b3fc5f7d5f15e46c), свойство содержит номер линии при записи графического изображения в ККМ. В случае, если используется методом [WideLoadLineData](Unimplemented-Methods#group___unimplemented_1gafcea40ff13608bb6532f189d6693da45), свойство содержит адрес строки памяти ККТ, с которой начнётся запись изображения. В том случае, если используется методами [PrintBarcodeGraph](Unimplemented-Methods#group___unimplemented_1gab194de7288cd6808c801f96b3470d412) или [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63), свойство задает высоту штрих-кода в точках. Диапазон значений: для метода [LoadLineData](Unimplemented-Methods#group___unimplemented_1ga0bd1c880b992c2c7a79a2e6726e94751) 0..199, в остальных случаях 0..1199.

Методы доступа: [Get_LineNumber](Getters_Setters#group___properties_1ga704cc019267a7dd005517612683ae6f6) , [Set_LineNumber](Getters_Setters#group___properties_1gaf9b328f180a01e1e37390c248d651dd2)

Используется методами: [LoadLineData](Unimplemented-Methods#group___unimplemented_1ga0bd1c880b992c2c7a79a2e6726e94751), [LoadLineDataEx](Unimplemented-Methods#group___unimplemented_1gaf2684f884f889663b3fc5f7d5f15e46c), [WideLoadLineData](Unimplemented-Methods#group___unimplemented_1gafcea40ff13608bb6532f189d6693da45), [PrintBarcodeGraph](Unimplemented-Methods#group___unimplemented_1gab194de7288cd6808c801f96b3470d412), [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63)

####  bool LineSwapBytes<a name="group___properties_1gad1556a7bba81b678e3e89292f30ce367"></a> 

Переворачивать байты при печати линии

0x80 <-> 0x01, 0x40 <-> 0x02 и.т.д.

Используется методами: [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63), [PrintLine](Methods#group___base_methods_1ga822f62333ad62e9e0bc861a12da07f9f)

Методы доступа: [Get_LineSwapBytes](Getters_Setters#group___properties_1ga8ce00092459f59e2c5331be37e18bd77), [Set_LineSwapBytes](Getters_Setters#group___properties_1gaa4d281731514885c5c5101f3cb73df2f)

####  int LogicalNumber<a name="group___properties_1gac50764c5755aa43bfd580923ed467676"></a>  

Номер в зале

Диапазон значений: 1..99.

Логический номер ККМ в торговом зале (внутренняя таблица ККМ номер 1, ряд 1, поле 1).

Методы доступа: [Get_LogicalNumber](Getters_Setters#group___properties_1ga234a638930619bca5918741e959e63b0)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  int MarkingType<a name="group___properties_1gabdf9dd0d02784a4ef4bd89730ba496ab"></a> 

Тип маркировки товара

Может принмать значения: 2 - Изделия из меха 3 - Лекарственные препараты 5 - Табачная продукция

Методы доступа: [Get_MarkingType](Getters_Setters#group___properties_1gac964c259a1d0fc76f71045d85533fd82), [Set_MarkingType](Getters_Setters#group___properties_1ga6c1c071fab90d787d69766c1c246e2e7)

Используется методами: [FNSendItemCodeData](Methods#group___base_methods_1gaa0b0af65c7a40a4d26e398a501e07b18)

####  int MAXValueOfField<a name="group___properties_1ga74cddf11c0452fe8becf520cb21078cb"></a>  

Максимальное значение поля

Максимальное значение поля внутренней таблицы настроек ККМ, если данное поле типа BIN (числовое) (см. свойство [FieldType](#group___properties_1gac4606d6530ecebd5a3ef1ce16b195a37)).

Методы доступа: [Get_MAXValueOfField](Getters_Setters#group___properties_1gae97cbbf1690879fb042abfbe092c106a)

Модифицируется методами: [GetFieldStruct](Methods#group___base_methods_1ga972c0449b7ae038a540f1b4ac7b77887)

####  int MessageCount<a name="group___properties_1gaeba57bd8e6d2f8ed15419c3b498f46b3"></a> 

Количество сообщений

Количество сообщений для передачи в ОФД.

Методы доступа: [Get_MessageCount](Getters_Setters#group___properties_1gaad6d5379283e47b90c80067a801e33bd), [Set_MessageCount](Getters_Setters#group___properties_1ga6d8654b10625c12001a508f470ce7dc0)

Модифицируется методами: [FNGetInfoExchangeStatus](Methods#group___base_methods_1gae08201b0bfd846525bf5e2153dfc097a)

####  int MessageState<a name="group___properties_1ga3199f997c149048e5a26e34b69515de6"></a> 

Состояние сообщения

Начато чтение сообщения для ОФД:

* 0 – Нет

* 1 – Да

Методы доступа: [Get_MessageState](Getters_Setters#group___properties_1ga250d6a39929909adefdfdd1aa42c9ce1), [Set_MessageState](Getters_Setters#group___properties_1ga45fa1246ac1a98b9695278556981b12a)

Модифицируется методами: [FNGetInfoExchangeStatus](Methods#group___base_methods_1gae08201b0bfd846525bf5e2153dfc097a)

####  int MINValueOfField<a name="group___properties_1ga741a2b3527352092cbf617f4061fcf59"></a>  

Минимальное значение поля

Минимальное значение поля внутренней таблицы настроек ККМ, если данное поле типа BIN (числовое) (см. свойство [FieldType](#group___properties_1gac4606d6530ecebd5a3ef1ce16b195a37)).

Методы доступа: [Get_MINValueOfField](Getters_Setters#group___properties_1gab60d7c42110432d8a52ca682fc62d3f0)

Модифицируется методами: [GetFieldStruct](Methods#group___base_methods_1ga972c0449b7ae038a540f1b4ac7b77887)

####  int ModelParamCount<a name="group___properties_1ga08bcb3317351607f50aac6bba79abbbd"></a> 

Количество параметров модели

Количество параметров модели. Доступно только для чтения

Методы доступа: [Get_ModelParamCount](Getters_Setters#group___properties_1gad6bc31cdccf416e1e7257c23f825fe49)

####  int ModelParamNumber<a name="group___properties_1ga124f79ea58fdb420bc4a1437f9b9efbe"></a>  

Номер параметра модели

Методы доступа: [Get_ModelParamNumber](Getters_Setters#group___properties_1ga26909d806dc2ea3fad54dd97cfd0ec84), [Set_ModelParamNumber](Getters_Setters#group___properties_1gac6febf1ee4cb275b467ed1fe9d17e1d1)

Используется методом: [ReadModelParamValue](Methods#group___base_methods_1ga3c9fe3b111bb75f4122c6e3bef1fafda)

####  int ModelParamValue<a name="group___properties_1ga6f731a277019bd7407d1a3d64946f2b1"></a> 

Значение параметра модели.

Методы доступа: [Get_ModelParamValue](Getters_Setters#group___properties_1ga44cf00ba1e194e8f454b5465e804a409)

Moдифицируется методом:[ReadModelParamValue](Methods#group___base_methods_1ga3c9fe3b111bb75f4122c6e3bef1fafda)

####  std::string NameCashReg<a name="group___properties_1gaea5e9e703d3bf84f9471879ceb880ef0"></a> 

Название денежного регистра

Наименования денежных регистров перечислены в «Инструкции по эксплуатации»/«Руководство оператора».

Методы доступа: [Get_NameCashReg](Getters_Setters#group___properties_1gabccd0dab646db521ad1d634f52b98d57)

Модифицируется методами: [GetCashReg](Methods#group___base_methods_1ga8d3f7652dddf0ee78840f3ac8a315a1b), [GetCashRegEx](Methods#group___base_methods_1gaeaf42b2f03c221c2d88e82f372ed4ad1)

####  std::string NameCashRegEx<a name="group___properties_1ga6a65974f3f3bdaf8033e2910168dca09"></a>  

Имя расширенного денежного регистра

Модифицируется методами: [GetCashRegEx](Methods#group___base_methods_1gaeaf42b2f03c221c2d88e82f372ed4ad1)

Методы доступа: [Get_NameCashRegEx](Getters_Setters#group___properties_1ga90bb93e0eff4203ed25ff27e1ddc2a11)

####  std::string NameOperationReg<a name="group___properties_1gaf64f749f1820789668fb70294a9236d2"></a> 

Название операционного регистра

Методы доступа: [Get_NameOperationReg](Getters_Setters#group___properties_1ga91fb6e483871efa027668b4355eff8ef)

Модифицируется методами: [GetOperationReg](Methods#group___base_methods_1gaf50a485a82d2866f0f9ff3427b1d8d54)

####  int NewPasswordTI<a name="group___properties_1ga0bde93863a3542c7504c547c8eebd0c5"></a>  

Новый пароль НИ

Числовой параметр, содержащий новый пароль налогового инспектора.

Допустимая длина: до 8 разрядов.

Методы доступа: [Get_NewPasswordTI](Getters_Setters#group___properties_1gacd405c67bba4fc6ac6a872124e2e76c4), [Set_NewPasswordTI](Getters_Setters#group___properties_1ga0ca01f2a1b27dd8e402622ef7a3c2922)

Используется методами: [Fiscalization](Methods#group___base_methods_1ga782341fd90da3bbd1eab920a3b288e5e)

Модифицируется методами: [GetFiscalizationParameters](Methods#group___base_methods_1gaea0f85e87da3d497040b42d3b973e6aa)

####  uint32_t NewSCPassword<a name="group___properties_1gaeaedc9765c92a31541173e1ae5a90927"></a>  

Новый пароль ЦТО

Методы доступа: [Get_NewSCPassword](Getters_Setters#group___properties_1ga38a3535c21c657eb45e8d2835bf0e657), [Set_NewSCPassword](Getters_Setters#group___properties_1ga2a23d6d3be8f3ed5588217f56ac869c0)

Используется методами:SetNewSCPassword

####  int OFDPollPeriod<a name="group___properties_1ga045cbe670e913ab95c483c7912b42e5c"></a>   

Пауза между сессиями обмена с ОФД

Время в секундах между попытками связи с ОФД

Методы доступа:[Get_OFDPollPeriod](Getters_Setters#group___properties_1gabb940039891d8b7830f5d23fb794ccee), [Set_OFDPollPeriod](Getters_Setters#group___properties_1gaad7689d1389ff3fb7c7f9e67699549db)

Используется при фоновом обмене с ОФД средствами драйвера 
**See also**: [AutoEoD](#group___properties_1gae17ff90b0d20fbdac4f125047c20744d)

#### int OFDPort<a name="group___properties_1ga98a0ffdc090ba0ab280b91fe617e8fb8"></a>   

Порт ОФД

TCP порт сервера ОФД

Методы доступа:[Get_OFDPort](Getters_Setters#group___properties_1ga5f32a8a911f6f0a76c86cd6fb80d13df), [Set_OFDPort](Getters_Setters#group___properties_1gafb1d77edcc4eb48f0dfee5fbdc851ed2)

Используется методами:[OFDExchange](Methods_common_ecr#group___common__ecr_1ga748255929ae029c07e360d124d528197)

#### std::string OFDServer<a name="group___properties_1ga165a1630151648125e00824c63c0dee5"></a>  

Адрес сервера ОФД

IP или DNS адрес сервера ОФД

Методы доступа:[Get_OFDServer](Getters_Setters#group___properties_1gad5942bd300baa065346f5fb72fbdc067), [Set_OFDServer](Getters_Setters#group___properties_1gae748b003172b592c7b07bd00e2a268d6)

Используется методами:[OFDExchange](Methods_common_ecr#group___common__ecr_1ga748255929ae029c07e360d124d528197)

####  bool OFDTicketReceived<a name="group___properties_1ga9308989079a8e3e92638c64adff668d4"></a>  

Получена ли квитанция из ОФД

Диапазон значений: True – Да, False – Нет.

Методы доступа: [Get_OFDTicketReceived](Getters_Setters#group___properties_1ga2eaba6edd6b8fc98935d08ae3be7889e), [Set_OFDTicketReceived](Getters_Setters#group___properties_1ga2a354768bcfa3b365d39334507d6c3a4)

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b)

####  int OpenDocumentNumber<a name="group___properties_1ga082b090db914cc21878bc6b4fa5f429a"></a> 

Сквозной номер документа

Диапазон значений: 0..9999.

Сквозной номер последнего документа ККМ.

Методы доступа: [Get_OpenDocumentNumber](Getters_Setters#group___properties_1ga64bea5d9cfd02590e8d6a8dcbeea8c9a)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [PrintDocumentTitle](Methods#group___base_methods_1ga9fcb7d797dd03a9bcdd1a8d091fe9c3b), [CashIncome](Methods#group___base_methods_1gaba64200fc90b64fb648e68cb896b16d8),[CashOutcome](Methods#group___base_methods_1gac7642930fa3edd9c110de355233631ef)

####  int OperationType<a name="group___properties_1gac8de020d0736a035e36292c47458858e"></a> 

Тип операции

Методы доступа: [Get_OperationType](Getters_Setters#group___properties_1gaca6e0e6e1153f14b9c282078079d2356), [Set_OperationType](Getters_Setters#group___properties_1gadd760f5fcbee4b48b4bcffe2e01dc604)

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b)

####  int OperatorNumber<a name="group___properties_1ga3a66e87b5b90efab035ce356125493bb"></a> 

Порядковый номер оператора, чей пароль был введен

Диапазон значений: 1..30.

Модифицируется:всеми методами, в которых используется пароль оператора.

Методы доступа: [Get_OperatorNumber](Getters_Setters#group___properties_1ga5da4e41bb592a39c608dcef0746b8279)

####  uint32_t Password<a name="group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1"></a> 

Пароль для исполнения метода драйвера

Допустимая длина: до 8 разрядов.

Методы доступа: [Get_Password](Getters_Setters#group___properties_1gaa0235296f8b21940333c36d7f51967f9), [Set_Password](Getters_Setters#group___properties_1ga001b0a1c4aa02a86055557559e9fdf96)

####  int PaymentItemSign<a name="group___properties_1ga8579b8d1cca2f6015428abb95d1f7ff4"></a> 

Признак предмета расчета

Возможные значения:

Значение  |Описание
--------- | ---------
1  |Товар
2  |Подакцизный товар
3  |Работа
4  |Услуга
5  |Ставка азартной игры
6  |Выигрыш азартной игры
7  |Лотерейный билет
8  |Выигрыш лотереи
9  |Предоставление РИД
10  |Платеж
11  |Агентское вознаграждение
12  |Составной предмет расчета
13  |Иной предмет расчета

Методы доступа: [Get_PaymentItemSign](Getters_Setters#group___properties_1ga0cd894a21e10e839b080ffb9eca0610a), [Set_PaymentItemSign](Getters_Setters#group___properties_1ga784c49eac571f4759c4354d6912cfa6f)

Используется методами: [FNOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4)

####  int PaymentTypeSign<a name="group___properties_1gadd0f8ac33dacda1e13622262994e253d"></a>  

Признак способа расчета

Возможные значения:

Значение  |Описание
--------- | ---------
1  |Предоплата 100%
2  |Частичная предоплата
3  |Аванс
4  |Полный расчет
5  |Частичный расчет
6  |Передача в кредит
7  |Оплата кредита

Методы доступа: [Get_PaymentTypeSign](Getters_Setters#group___properties_1gad44ffc4dc4bec34a74b57de40f133c62), [Set_PaymentTypeSign](Getters_Setters#group___properties_1ga304b6800ec2eb864882c4440d0fcf754)

Используется методами: [FNOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4)

####  bool PointPosition<a name="group___properties_1gad35ce9a101ce8cabc9054214d8b7ca54"></a>  

Положение точки

Признак положения десятичной точки. 
FALSE – десятичная точка отделяет 0 разрядов, TRUE – десятичная точка отделяет 2 разряда.

Методы доступа: [Get_PointPosition](Getters_Setters#group___properties_1ga5fb48f24ab50fc6fac846b4fa84372cf), [Set_PointPosition](Getters_Setters#group___properties_1ga399eb59708fbe75f0e01d0daa0c86628)

Используется методами: [SetPointPosition](Methods#group___base_methods_1gac0be67827455698e26cf42a2e15d8396)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  int PortNumber<a name="group___properties_1ga9ae86a3514cba0e464401a23bea14be8"></a> 

Номер порта

Порт ККМ, через который она подключена к ПК или какому-либо другому устройству.

Диапазон значений: 0..255 (0 – порт 1, 1 – порт 2, 2 – порт 3 и т.д.).

Модифицируется:[GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

Используется методами: [SetExchangeParam](Methods#group___base_methods_1gaf57274c262d3377f21bd68483c3425dc),[GetExchangeParam](Methods#group___base_methods_1ga4c68f1dbb2b2f6cb0e205497237bd520)

Методы доступа: [Get_PortNumber](Getters_Setters#group___properties_1gac436c282b5d1a36ca1f15fefa0dc48d4), [Set_PortNumber](Getters_Setters#group___properties_1ga8240ff097e96c783d804bcee6d2eaeee)

####  double PowerSourceVoltage<a name="group___properties_1gad3c3d9f843fe03bacd59d5ee9381f2be"></a> 

Напряжение источника питания

Методы доступа: [Get_PowerSourceVoltage](Getters_Setters#group___properties_1gabc32073bb4706a8e5f7c2e934c1c8abb)

Модифицируется методом: [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool PresenterIn<a name="group___properties_1ga217de8834e31d4a651f97006e0e61481"></a>  

Вход накопителя

Установленный параметр «1» означает, что на входе накопителя есть бумага. 
В поле флагов соответствует биту номер 12. 
Бит 12 – Бумага на входе в презентер (0 – отсутствует, 1 – есть).

Методы доступа: [Get_PresenterIn](Getters_Setters#group___properties_1gab41b4524615bbe2ddd3bd978e46f677e)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool PresenterOut<a name="group___properties_1ga21ad950d2ade6135462f68403c91cc87"></a>  

Выход накопителя

Установленный параметр «1» означает, что на входе накопителя есть бумага. 
В поле флагов соответствует биту номер 13. 
Бит 13 – Бумага на выходе из презентера (0 – нет, 1 – есть).

Методы доступа: [Get_PresenterOut](Getters_Setters#group___properties_1gafdffce67329266f30c755584ca6705b6)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  int64_t Price<a name="group___properties_1gac626984dc492a9261fe787c046582a29"></a> 

Цена

Цена за единицу товара.

Используется методами: [Buy](Methods#group___base_methods_1ga52404824a9fcd8b525b5ebeb64101310), [ReturnBuy](Methods#group___base_methods_1ga51e4d054109f48098fa6547867a1868e), [ReturnSale](Methods#group___base_methods_1ga45e2bebe8f9b98a46ce2e00654eb9419), [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f), [Storno](Methods#group___base_methods_1ga9a93b6de070866fbe1ad5bdae13341bc), [FNOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4)

Методы доступа: [Get_Price](Getters_Setters#group___properties_1gacb7e35c6f7e1cdb97a695ec125b36c24), [Set_Price](Getters_Setters#group___properties_1ga22cf6cf7a233283f41b2d9c87efa59c2)

####  int PrintBarcodeText<a name="group___properties_1ga3b4e13e831759297a0818e4b0ba8f8f3"></a> 

Печать текста штрих-кода

Задает способ печати текста штрихкода. Допустимые значения свойства:

0 - не печатать 1 - печатать снизу 2 - печатать сверху 3 - печатать сверху и снизу

Используется методами: [PrintBarcodeGraph](Unimplemented-Methods#group___unimplemented_1gab194de7288cd6808c801f96b3470d412), [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63).

Методы доступа: [Get_PrintBarcodeText](Getters_Setters#group___properties_1gaf9f56f089c7e1ee76cd51953c1367f55), [Set_PrintBarcodeText](Getters_Setters#group___properties_1gac3050343302219015207d745c33e58dd)

####  int PrintWidth<a name="group___properties_1ga35d9d2f39eff42283b9815d452292668"></a> 

Ширина печати

Ширина области печати в точках.

Диапазон значений: 0..65536.

Методы доступа: [Get_PrintWidth](Getters_Setters#group___properties_1ga3d39cc24589d79e169028771987d1d1f)

Модифицируется методами: [GetFontMetrics](Methods#group___base_methods_1ga360a44e2d7d29d9db09fc268c5cfe539)

####  int ProtocolType<a name="group___properties_1ga08aea3e5990ace4e5f4209fc6c5ba9e1"></a>  

Тип протокола.

Значение  |Протокол
--------- | ---------
0  |Cтандартный
1  |Протокол ККТ 2.0

Методы доступа: [Get_ProtocolType](Getters_Setters#group___properties_1gacbb9a97327abb329dc3c403226fbf37e), [Set_ProtocolType](Getters_Setters#group___properties_1gae63fb0428f786a7dc6164e58effaebcf)

Используется методами: [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)

####  double Quantity<a name="group___properties_1gae814bb9f78a2fe4e9add2ddbec374975"></a> 

Количество

Количество товара.

Диапазон значений: от 0.001 до 9999999.999,то есть округляется до трёх знаков после запятой.

Используется методами: [Buy](Methods#group___base_methods_1ga52404824a9fcd8b525b5ebeb64101310), [ReturnBuy](Methods#group___base_methods_1ga51e4d054109f48098fa6547867a1868e), [ReturnSale](Methods#group___base_methods_1ga45e2bebe8f9b98a46ce2e00654eb9419), [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f), [Storno](Methods#group___base_methods_1ga9a93b6de070866fbe1ad5bdae13341bc), [FNOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4)

Методы доступа: [Get_Quantity](Getters_Setters#group___properties_1gac8eef6071d3ef32185c8fd566e263705), [Set_Quantity](Getters_Setters#group___properties_1ga17604b5ccfd64c56e627de95f594b1cd)

####  int QuantityOfOperations<a name="group___properties_1gaa28f4dc55a04baf0a2a75fe480b9b134"></a>  

Количество операций

Количество выполненных операций регистрации (продаж, покупок, возвратов продаж или возвратов покупок) в чеке.

Диапазон значений: от 1 до максимально разрешённого количества операций регистраций в чеке для данной ККМ и версии ПО.

Модифицируется методом: [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225).

Методы доступа: [Get_QuantityOfOperations](Getters_Setters#group___properties_1ga202f1c9ee50696c8a69ed0d4cb91b655)

####  bool QuantityPointPosition<a name="group___properties_1ga8c4ec802038c1c3f6736029e0528a4ab"></a>  

Положение точки в количестве

Признак положения десятичной точки в количестве товара. 
TRUE – три знака после запятой (ХХХХХХХ.ХХХ); 
FALSE – шесть знаков после запятой (ХХХХ.ХХХХХХ, так называемый режим увеличенной точности количества).

Методы доступа: [Get_QuantityPointPosition](Getters_Setters#group___properties_1ga3adc1faa2696df6f4f1e1440967484d9)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  int ReceiptNumber<a name="group___properties_1ga92a06def2b034c92049049ace2a89f45"></a> 

Номер чека

Методы доступа: [Get_ReceiptNumber](Getters_Setters#group___properties_1ga715517658ae128954843cf9729fdfb61), [Set_ReceiptNumber](Getters_Setters#group___properties_1ga3b3f2983b23fb8166efff661761e78c5)

Модифицируется методами: [FNBuildCorrectionReceipt](Methods#group___base_methods_1ga83d6f56e4721143936f519bdd66e900c), [FNGetCurrentSessionParams](Methods#group___base_methods_1gab5f986b429ca1fb4cfe80ba039cd5fcf)

####  bool ReceiptRibbonIsPresent<a name="group___properties_1ga1049c26016c17173e49cd96ffa175418"></a> 

Рулон чековой ленты есть

Признак наличия в ККМ рулона чековой ленты. 
FALSE – рулона чековой ленты нет, TRUE – рулон чековой ленты есть.

Методы доступа: [Get_ReceiptRibbonIsPresent](Getters_Setters#group___properties_1ga5a90bd5e8a9db9b3f1dd84cae75a4ac8)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool ReceiptRibbonLever<a name="group___properties_1gaca0f56870b04ec1d07c17bec2ebefaec"></a>  

Рычаг термоголовки чековой ленты

Признак положения рычага термоголовки чековой ленты. 
TRUE – рычаг термоголовки чековой ленты поднят; 
FALSE – рычаг термоголовки чековой ленты опущен.

Методы доступа: [Get_ReceiptRibbonLever](Getters_Setters#group___properties_1ga54a035705d8064d04524afad82d4cbd0)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool ReceiptRibbonOpticalSensor<a name="group___properties_1gaa2f3c364e88edc530831a57127aa26bf"></a> 

Оптический датчик чековой ленты

Признак прохождения чековой ленты под оптическим датчиком чековой ленты. 
FALSE – чековой ленты нет под оптическим датчиком; 
TRUE – чековая лента проходит под оптическим датчиком.

Методы доступа: [Get_ReceiptRibbonOpticalSensor](Getters_Setters#group___properties_1gaf3803e34d2e1f05b86945f490f5071c5)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool ReconnectPort<a name="group___properties_1ga6af34a909568335446e745ca8e8dcadc"></a> 

Переподключать соединение в случае отсутствия связи.

Методы доступа: [Get_ReconnectPort](Getters_Setters#group___properties_1ga8d8123d0169737250a3dda436f02041d)

####  int RegisterNumber<a name="group___properties_1gabcb5e2218cd292d08e684f5176279161"></a> 

Номер регистра

Номер регистра в командах работы с денежными или операционными регистрами.

Диапазон значений: 0..255.

Используется методами: [GetCashReg](Methods#group___base_methods_1ga8d3f7652dddf0ee78840f3ac8a315a1b), [GetCashRegEx](Methods#group___base_methods_1gaeaf42b2f03c221c2d88e82f372ed4ad1)

Методы доступа: [Get_RegisterNumber](Getters_Setters#group___properties_1ga7915c6e3fb8303bf99cf9d71160b392f), [Set_RegisterNumber](Getters_Setters#group___properties_1ga6d8ed5377d2135fdac30bbdeceeba593)

####  int RegistrationNumber<a name="group___properties_1gad883d00ab08f0c16eabfbb842524a7d6"></a> 

Количество перерегистраций

Количество перерегистраций (фискализаций), проведенных на ККМ.

Диапазон значений: 0..16.

Используется методами: [FNGetExpirationTime](Methods#group___base_methods_1ga0a06ef026f668f2f3730024aa5c46d0e), [GetFiscalizationParameters](Methods#group___base_methods_1gaea0f85e87da3d497040b42d3b973e6aa), [FNGetFiscalizationResultByNumber](Methods#group___base_methods_1ga2388c9d8c31864c7b169dc27689aa708).

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [Fiscalization](Methods#group___base_methods_1ga782341fd90da3bbd1eab920a3b288e5e), [FNGetExpirationTime](Methods#group___base_methods_1ga0a06ef026f668f2f3730024aa5c46d0e).

Методы доступа: [Get_RegistrationNumber](Getters_Setters#group___properties_1gaff9ea734c20fde8b1a13ed195c14addc), [Set_RegistrationNumber](Getters_Setters#group___properties_1ga9d88c204ad4191562a6dd9147df993f4)

####  int RegistrationReasonCode<a name="group___properties_1ga01f90fa001f9c26aaa176822b79e13a1"></a>  

Код причины перерегистрации

Допустимые значения:

* 1 – замена ФН;

* 2 – замена ОФД;

* 3 – изменение реквизитов;

* 4 – изменение настроек ККТ.

Методы доступа: [Get_RegistrationReasonCode](Getters_Setters#group___properties_1ga92ab76c31609becf3f47550fafba5596), [Set_RegistrationReasonCode](Getters_Setters#group___properties_1gacae4d9403abf25238f9dd951338579be)

Используется методами: [FNBuildRegistrationReport](Methods#group___base_methods_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2).

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b), [FNGetFiscalizationResult](Methods#group___base_methods_1ga537b79f46b795e8b77a41d85c669f45a).

####  bool ReportType<a name="group___properties_1ga54b90800c63e7744a7d1c5485f7568ae"></a> 
Тип отчёта

Признак типа отчета: TRUE – полный, FALSE – короткий..

Используется методами: [FiscalReportForDatesRange](Methods#group___base_methods_1ga15d918a807462c245523cd4fde3e8888), [FiscalReportForSessionRange](Methods#group___base_methods_1ga0f1269bde4be8e69c1c9c2638564bcea)

Методы доступа: [Get_ReportType](Getters_Setters#group___properties_1ga9fcf114dc14d67a0c92a878d6cf9bf70), [Set_ReportType](Getters_Setters#group___properties_1gaa6f4a841bebf0b015231b640bce62d99)

####  int ReportTypeInt<a name="group___properties_1gafa398ecf9159c774cc9d6bac7589d1c7"></a> 

Тип отчета

Тип отчет регистрации КТТ.

Возможные значения:

Значение  |Тип отчета
--------- | ---------
0  |Отчет о регистрации КТТ
1  |Отчет об изменении параметров регистрации ККТ, в связи с заменой ФН
2  |Отчет об изменении параметров регистрации ККТ без замены ФН

Методы доступа:[Get_ReportTypeInt](#group___properties_1ga4bb08e043d3027a61d41c33710b2b5d4), [Set_ReportTypeInt](#group___properties_1gabe25b35144dfd37c8a9b1412ef61bb73)

Используется методом:[FNBeginRegistrationReport](Methods#group___base_methods_1gaf0dcdcbccb949e6435e77c4684d9e4b4)

####  int RequestType<a name="group___properties_1ga4f02124cd8c40b0f3b37bb0b79977941"></a> 

Тип запроса

Используется методами: [FNResetState](Methods#group___base_methods_1ga9c06d66c76791e9e89b4a82f650ab110)

Методы доступа: [Get_RequestType](Getters_Setters#group___properties_1ga8b93c7b23d7436ee65e4f2dd4e16753e), [Set_RequestType](Getters_Setters#group___properties_1gae1faf75be502b0e6de08669a411ccdbe)

####  int ResultCode<a name="group___properties_1gaa80cbc9da382cd9be76d05f400556cf5"></a>  

Код ошибки

Свойство содержит код ошибки, возвращаемый ККМ в результате выполнения последней операции. Если ошибки не произошло, то значение данного свойства устанавливается в 0 (Ошибок нет).

Модифицируется:всеми методами.

Методы доступа: [Get_ResultCode](Getters_Setters#group___properties_1gab9ae9b035d8f0fcf8a5e5dc66e19cc8c)

####  std::string ResultCodeDescription<a name="group___properties_1ga21bb38376b6409821ac21acdc1e7a311"></a> 

Описание кода ошибки

Свойство содержит строку с описанием на русском языке кода ошибки, возникшей в результате последней операции (см. столбец «Описание ошибки» в разделе ResultCode).

Модифицируется:всеми методами.

Методы доступа: [Get_ResultCodeDescription](Getters_Setters#group___properties_1ga95b70ff536b5547b7422a958e5542fac)

####  std::string RNM<a name="group___properties_1gab0ab67d93a73bd04342af7fc26c334c2"></a> 

РНМ

Текстовый параметр (строка), содержащий регистрационный номер машины.
Максимальная допустимая длина строки:

* 10 символов (5 байт) при использовании методами [Fiscalization](Methods#group___base_methods_1ga782341fd90da3bbd1eab920a3b288e5e) и [GetFiscalizationParameters](Methods#group___base_methods_1gaea0f85e87da3d497040b42d3b973e6aa) и

* 14 (7 байт) при использовании методами [FiscalizationWithLongRNM](Unimplemented-Methods#group___unimplemented_1gadd6f52d087cb131517e69ee7a7628018) и [GetLongSerialNumberAndLongRNM](Unimplemented-Methods#group___unimplemented_1ga9f639c1ee6b92c097e8ebf3105eab12f).
Разрешены только символы «0», «1», «2», «3», «4», «5», «6», «7», «8» и «9» (WIN1251-коды цифр).
Если строка короче 10/14 символов, то она дополняется символами «0» слева до 10/14 символов.

Диапазон значений: 1..99.

Методы доступа: [Get_RNM](Getters_Setters#group___properties_1ga24c4299e405d22ef9a42082f715bbd98), [Set_RNM](Getters_Setters#group___properties_1ga5a123c678dffbb366e61c86b50bd8ef4)

Используется методами[Fiscalization](Methods#group___base_methods_1ga782341fd90da3bbd1eab920a3b288e5e)

Модифицируется методами: [GetFiscalizationParameters](Methods#group___base_methods_1gaea0f85e87da3d497040b42d3b973e6aa)

####  int RoundingSumm<a name="group___properties_1gad369aa0091126bbf115d648b10faadf3"></a> 

Сумма округления

Методы доступа: [Get_RoundingSumm](Getters_Setters#group___properties_1ga32a20bd396d8502c8c87143d8aad19a4), [Set_RoundingSumm](Getters_Setters#group___properties_1ga973b7110035edfd2511b0450a5e216c8)

Используется методами: [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b)

####  int RowNumber<a name="group___properties_1gac048d4ec406d94f795937f6c98cef123"></a>  

Номер ряда

Номер ряда (количество рядов) внутренней таблицы настроек ККМ

Диапазон значений: 1..255.

Методы доступа: [Get_RowNumber](Getters_Setters#group___properties_1gaf2d0a69c86f2322251eb4a3e835a7717), [Set_RowNumber](Getters_Setters#group___properties_1ga31bb6f4a82930f722948898a7256ddd2)

Используется методами[WriteTable](Methods#group___base_methods_1ga83df009f846e41e399a47f4e2c843a97), [ReadTable](Methods#group___base_methods_1ga892e4751efdb0742f50ffa2482f60729)

Модифицируется методами: [GetTableStruct](Methods#group___base_methods_1ga13f81d22b3c18b32d548884355cf1c51)

####  int RunningPeriod<a name="group___properties_1ga21196e28b3afa8b140f19af1156120d1"></a>  

Период прогона

Период вывода тестового чека в минутах в режиме тестового прогона.

Диапазон значений: 1..99.

Методы доступа: [Get_RunningPeriod](Getters_Setters#group___properties_1ga98f1c6903b5781a0f738c2a7ffedb292), [Set_RunningPeriod](Getters_Setters#group___properties_1ga4b1e54ce6424dc31bdec5f50fbe057b1)

Используется методами[Test](Methods#group___base_methods_1ga3cb97243887804a7aa18772d26ad9a74)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [FNGetSerial](Methods#group___base_methods_1ga45653c758f23c4bd7904ff96fc373c75), [FNGetStatus](Methods#group___base_methods_1ga418dd0cce3e90b2749015b64a0375bb9)

####  uint32_t SCPassword<a name="group___properties_1ga055b7a4bb233b13f89be9a1f66b64891"></a>  

Пароль ЦТО.

Методы доступа: [Get_SCPassword](Getters_Setters#group___properties_1gae7d5cc87f877db0d182b97f4514db69c), [Set_SCPassword](Getters_Setters#group___properties_1ga8947ed03035508349bc878b8dece03d8)

Используется методами:SetSCPassword

####  std::string SerialNumber<a name="group___properties_1gaa32777d960697ab6c945a6501b1827fe"></a>  

Заводской номер

Текстовый параметр (строка), содержащий серийный номер ККМ.

Диапазон значений: количество символов в строке не должно превышать 8 (5 байт).
Разрешены только символы «0», «1», «2», «3», «4», «5», «6», «7», «8» и «9» (WIN1251-коды цифр).
Если номер на ККМ не введен, то свойство содержит строку «не введен».

Методы доступа: [Get_SerialNumber](Getters_Setters#group___properties_1ga975665de023dde00163f10609aa56283), [Set_SerialNumber](Getters_Setters#group___properties_1gabb5c5d448e470fbac2e7568d77e43c21)

Используется методами[SetSerialNumber](Methods#group___base_methods_1gaeee108d4d216efc6bafdbfe7021d81e0)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [FNGetSerial](Methods#group___base_methods_1ga45653c758f23c4bd7904ff96fc373c75), [FNGetStatus](Methods#group___base_methods_1ga418dd0cce3e90b2749015b64a0375bb9)

####  int SessionNumber<a name="group___properties_1gaf553f965df1812894895877cb4d43da0"></a>  

Номер смены

Номер последней закрытой на ККМ смены.

Методы доступа: [Get_SessionNumber](Getters_Setters#group___properties_1ga0bedc24b6f31eaba5ed2e51ddbedefe3), [Set_SessionNumber](Getters_Setters#group___properties_1gaac2958ce059162d5bdb249cbfc244383)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [FNGetCurrentSessionParams](Methods#group___base_methods_1gab5f986b429ca1fb4cfe80ba039cd5fcf), [GetFiscalizationParameters](Methods#group___base_methods_1gaea0f85e87da3d497040b42d3b973e6aa), [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b), [Fiscalization](Methods#group___base_methods_1ga782341fd90da3bbd1eab920a3b288e5e), [FNOpenSession](Methods#group___base_methods_1ga1ace1270f87bd2364e6727901daea519)

####  bool ShowProgress<a name="group___properties_1gaaefa0960a59890f92368f03fb796e26b"></a>  

Показывать прогресс

Показывать окно прогресса во время загрузки изображения (TRUE – показывать, FALSE – не показывать).

Используется методом: [LoadImage](Methods#group___base_methods_1gad0d6f3a68c245eb2f2344538ccf9e11b)

Методы доступа: [Get_ShowProgress](Getters_Setters#group___properties_1ga2dc99841848f41f9af8b899f9067cb46), [Set_ShowProgress](Getters_Setters#group___properties_1ga795df7b481d1133197a6472dfde84fb4)

#### bool ShowTagNumber<a name="group___properties_1ga4338eb757715a10703cedd0e8677e0d7"></a> 

Выводить номер тэга

Если установлен, при выводе данных чека по ФД в строку добавляется номер тэга.

Методы доступа:[Get_ShowTagNumber](Getters_Setters#group___properties_1gaec0bc433151179b9183d5a72ec97e719), [Set_ShowTagNumber](Getters_Setters#group___properties_1ga38594983ab525c0bf52367b1757fc51f)

Используется методами:[FNGetDocumentAsString](Methods#group___base_methods_1gab312593abe7ee165aa1dc31fb3687954)

####  bool SkipPrint<a name="group___properties_1ga4e67b10329adca88a8f624588db0f850"></a> 

Не печатать чек

> Deprecated: для отключения печати стоит использовать метод

**See also**: [SetDeviceFunction](Methods_programming#group___programming_1gad38c0338a5f5b00ead549886180a122f) с [DFE_SkipAllPrinting](#classclassic__interface_1ae7a20684dc499519c5320949a0dd9f1ba1b68af921c63a316074062164fa648b0)

Методы доступа: [Get_SkipPrint](Getters_Setters#group___properties_1gaaeb3321070e2ccd010c005bd3ed77c8f), [Set_SkipPrint](Getters_Setters#group___properties_1ga5382c2f5768dc264f6b02f79d337f827)

####  int SKNOStatus<a name="group___properties_1ga2ee36a0c5ea7bdc08ec9227bfded5964"></a> 

Статус СКНО

Последний статус СКНО (Для белорусских ККТ)

Допустимые значения: 0000…0FFFh (FFFh – некорректный статус)

№ бита  |назначение бита
--------- | ---------
0  |Занят «1»/свободен «0»;
1  |СКЗИ, есть «1»/нет «0»;
2  |Соединение с сервером, есть «1»/нет «0»;
3  |Запрет обслуживания по окончанию сертификата СКЗИ, есть «1»/нет «0»;
4  |Запрет обслуживания по не переданным суточным отчетам (Z-отчетам), есть «1»/нет «0»;
5  |Запрет обслуживания по переполнению памяти СКНО, есть «1»/нет «0»;
6  |Идентификация прошла успешно, да «1»/нет «0»;
7  |Смена открыта, да «1»/нет «0»;
8  |Не завершена процедура по переданному документу, да «1»/нет «0»;
9  |Наличие в памяти СКНО не переданных документов да «1»/нет «0»;
10  |Превышен максимальный размер электронного кассового документа да «1»/нет «0»;
11  |СКНО исправно да «1»/нет «0»;
12…15  |Зарезервировано (Всегда «0»).

Методы доступа: [Get_SKNOStatus](Getters_Setters#group___properties_1ga041163f40c95f741dce8af435f1db68c), [Set_SKNOStatus](Getters_Setters#group___properties_1ga4f1d6da85868739425e39b00f9fb4ebd)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

####  bool SlipDocumentIsMoving<a name="group___properties_1ga3bc36beefe338b84037d611151520c58"></a> 

Подкладной документ проходит

Признак прохождения подкладного документа под датчиком контроля подкладного документа. 
FALSE – подкладной документ отсутствует под датчиком контроля подкладного документа, 
TRUE – подкладной документ проходит под датчиком контроля подкладного документа.

Методы доступа: [Get_SlipDocumentIsMoving](Getters_Setters#group___properties_1ga7c572f03a4c90c2b2f523bc354f8a771)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  bool SlipDocumentIsPresent<a name="group___properties_1ga64edbded5f00be83bcb2df674966ad4d"></a>  

Подкладной документ есть

Признак наличия в ККМ подкладного документа. 
FALSE – подкладного документа нет, TRUE – подкладной документ есть.

Методы доступа: [Get_SlipDocumentIsPresent](Getters_Setters#group___properties_1gaf6750f873d7ed1bbbb1f47505283790b)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225)

####  std::string StringForPrinting<a name="group___properties_1ga6464258ce5e87133cb41f79db27213b5"></a>  

Строка для печати

Строка символов для печати.

Количество символов, которые будут выведены на печать, зависит от модели ККМ, ширины строки на ленте, параметров настроек ККМ (например, перенос длинных строк), шрифта, которым печатается строка.

Методы доступа: [Get_StringForPrinting](Getters_Setters#group___properties_1ga84b875be136b38da9ce10319ff24dff4), [Set_StringForPrinting](Getters_Setters#group___properties_1ga501de83f8aa064eff397c9461420c35d)

Используется методами:[CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6), [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b), [FNOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4), [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f), [ReturnSale](Methods#group___base_methods_1ga45e2bebe8f9b98a46ce2e00654eb9419), [Buy](Methods#group___base_methods_1ga52404824a9fcd8b525b5ebeb64101310), [ReturnBuy](Methods#group___base_methods_1ga51e4d054109f48098fa6547867a1868e), [Charge](Methods#group___base_methods_1ga1f9b0598060c53a6cb2c0d413d389548), [Discount](Methods#group___base_methods_1ga2b3b351f6d672365a82f2426a8a26d27), [Storno](Methods#group___base_methods_1ga9a93b6de070866fbe1ad5bdae13341bc), [StornoCharge](Methods#group___base_methods_1ga87bc6e16db9643b0f861d2384f6d9c39), [StornoDiscount](Methods#group___base_methods_1ga3787251c60256a2f9c2d3d15ce7ff534), [PrintString](Methods#group___base_methods_1ga0d640642449312dabb64a9387d69b062), [PrintWideString](Methods#group___base_methods_1ga725eaca6dddeb76eb900288ddde19cb4), [PrintStringWithFont](Methods#group___base_methods_1gac5e40ec05a7e39f02513805a6f7ca0e6)

Модифицируется методами:[FNGetDocumentAsString](Methods#group___base_methods_1gab312593abe7ee165aa1dc31fb3687954)

####  int StringQuantity<a name="group___properties_1ga1e085fa78324a8a1f3641c3dc268ea06"></a> 

Количество строк

Количество строк, на которое необходимо продвинуть документ.

Диапазон значений: 1..255 (максимальное количество строк определяется размером буфера печати, но не превышает 255).

Методы доступа: [Get_StringQuantity](Getters_Setters#group___properties_1gae073b11b67eb9500854488754e2c0298), [Set_StringQuantity](Getters_Setters#group___properties_1ga3bb3c5ba5253eb8e5d3ff3ff8cbdae47)

Используется методами: [FeedDocument](Methods#group___base_methods_1ga5c6d2905f7949dbaf8013beb99fc19d4)

####  int64_t Summ1<a name="group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29"></a> 

Сумма1.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [CashIncome](Methods#group___base_methods_1gaba64200fc90b64fb648e68cb896b16d8), [CashOutcome](Methods#group___base_methods_1gac7642930fa3edd9c110de355233631ef), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Модифицируется методами: [FNGetNonClearableSumm](Methods#group___base_methods_1ga57454a08a54ab2a52b9e092b20260a02)

Методы доступа: [Get_Summ1](Getters_Setters#group___properties_1gad955a84891a5d0c2f19cc672cd29d9d4), [Set_Summ1](Getters_Setters#group___properties_1ga5218458c16d072fd6754d507bdc522f0)

####  int64_t Summ10<a name="group___properties_1gac32b675993b12f9f363654ed6f883dc0"></a> 

Сумма10.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ10](Getters_Setters#group___properties_1ga524d5fa3fcc4ca1417f1841872f2e941), [Set_Summ10](Getters_Setters#group___properties_1ga482a4ee56979f15048fbf31686b94d05)

####  int64_t Summ11<a name="group___properties_1ga7fd22c7997758962c197d46de61eeffe"></a>  

Сумма11.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ11](Getters_Setters#group___properties_1gad3cc7a9f3f43c4d33cc84a57795e3e90), [Set_Summ11](Getters_Setters#group___properties_1ga8e29613b9954f30b09191ca6017c5058)

####  int64_t Summ12<a name="group___properties_1ga938dad2c1564af35e514989dc4296625"></a>  

Сумма12.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ12](Getters_Setters#group___properties_1gabf95e5c4c6367f8fb6d5b54bf3b65e58), [Set_Summ12](Getters_Setters#group___properties_1gad1a2c410eb594d66e72bccbecb7ef2cc)

####  int64_t Summ13<a name="group___properties_1ga61a458c2448665929f94045992b4f7fe"></a>  

Сумма13.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ13](Getters_Setters#group___properties_1ga244d352e3f47be188ea818531288dfba), [Set_Summ13](Getters_Setters#group___properties_1ga70bab13275dc1189c21a4f3c573a431b)

####  int64_t Summ14<a name="group___properties_1ga5bccaa379c46bbb5a49b0ff18167156d"></a>  

Сумма14.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ14](Getters_Setters#group___properties_1ga98bbb5a2da30f4b4d478bf2599ece64d), [Set_Summ14](Getters_Setters#group___properties_1gaf1b8f09dd1337f0a99f354ceb20cb192)

####  int64_t Summ15<a name="group___properties_1ga1d5b05fefc64523cc5de518e30703951"></a>  

Сумма15.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ15](Getters_Setters#group___properties_1ga4dbb0955deb446642594e72a89f6a0e1), [Set_Summ15](Getters_Setters#group___properties_1ga6c96cb8857a0391a7e8ca454bc7ae4e3)

####  int64_t Summ16<a name="group___properties_1gab578653a3da1248e92b5c4a1e572446c"></a>  

Сумма16.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ16](Getters_Setters#group___properties_1ga46912aa8d0b07181b416b054cb9d1ce0), [Set_Summ16](Getters_Setters#group___properties_1ga038c046ccf211e2f9d1e1cb7504220c8)

####  bool Summ1Enabled<a name="group___properties_1ga7ea720f192e5048458edfc4113c76387"></a>  

Сумма1 вкл

Методы доступа: [Get_Summ1Enabled](Getters_Setters#group___properties_1gad90dd619c05454d93730caa55e4b1c0d), [Set_Summ1Enabled](Getters_Setters#group___properties_1gacca97f4f8e4e7354fa8bfa0422e9ab7d)

Используется методами: [FNOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4)

####  int64_t Summ2<a name="group___properties_1gae72561e31be15f48c238c6d405237446"></a>  

Сумма2.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Модифицируется методами: [FNGetNonClearableSumm](Methods#group___base_methods_1ga57454a08a54ab2a52b9e092b20260a02)

Методы доступа: [Get_Summ2](Getters_Setters#group___properties_1gace9428f0715db6d7e681ca6c1e97f625), [Set_Summ2](Getters_Setters#group___properties_1ga5af2bee556737693f42a148dac81ebb1)

####  int64_t Summ3<a name="group___properties_1ga6aa74e872033dd4becbfb8a7eb10fec8"></a>  

Сумма3.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Модифицируется методами: [FNGetNonClearableSumm](Methods#group___base_methods_1ga57454a08a54ab2a52b9e092b20260a02)

Методы доступа: [Get_Summ3](Getters_Setters#group___properties_1ga7c14708a7f50228483b51771e9d4fc10), [Set_Summ3](Getters_Setters#group___properties_1ga84edb746bc2aa4edae958243eec9399e)

####  int64_t Summ4<a name="group___properties_1ga1427c65b8ab695dc9acfe81b6ad29a7c"></a> 

Сумма4.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Модифицируется методами: [FNGetNonClearableSumm](Methods#group___base_methods_1ga57454a08a54ab2a52b9e092b20260a02)

Методы доступа: [Get_Summ4](Getters_Setters#group___properties_1ga2226c9e86d3bca489eafcf37278ea890), [Set_Summ4](Getters_Setters#group___properties_1ga36639d6dd4c772012ef8fcfbdde5b920)

####  int64_t Summ5<a name="group___properties_1gaaa413f918ef3ce78926c42b4849aaae5"></a> 

Сумма5.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ5](Getters_Setters#group___properties_1gad29393394b63823c8302d1dd6c65eebd), [Set_Summ5](Getters_Setters#group___properties_1ga1e2b0ecc78d5018d2ee2008d0a3fccc3)

####  int64_t Summ6<a name="group___properties_1gacadcc50af0653404274b90cd6aa16f1c"></a>  

Сумма6.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ6](Getters_Setters#group___properties_1ga9a110bd7f0ce7f54e5bcfb93e21b80aa), [Set_Summ6](Getters_Setters#group___properties_1ga3625af0c58388f757be97621f0449203)

####  int64_t Summ7<a name="group___properties_1gabcf5ffaf4ad76016ce20f3e73c361796"></a>  

Сумма7.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ7](Getters_Setters#group___properties_1gae9f56bb488a170608d4af8f7286d94b4), [Set_Summ7](Getters_Setters#group___properties_1gae5ef409b15bb7b8772f5ae94422fe926)

####  int64_t Summ8<a name="group___properties_1gad0454ca0bbf08b3afd37d2eb0570b254"></a>  

Сумма8.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ8](Getters_Setters#group___properties_1ga65883a94e4dd114de742f9e5ed2acdd9), [Set_Summ8](Getters_Setters#group___properties_1ga2378187632c1d1a3598755de66f699d1)

####  int64_t Summ9<a name="group___properties_1gaa25f0adf4dd0ef8493899cfdefaede2d"></a> 

Сумма9.

Свойство, используемое для хранения наличных значений денежных сумм. Передается в копейках.

Используется методами: [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Summ9](Getters_Setters#group___properties_1gac1403f3329f08d07c33ce9936785f728), [Set_Summ9](Getters_Setters#group___properties_1gaecc7f164d0d7de42d4df931ea865d501)

####  int SwapBytesMode<a name="group___properties_1gaf01e4c0410b7684daf7fef29eb54cb07"></a>  

Режим переворачивания байта

Режим переворачивания байт при печати графики линией. 0: Переворачивать 1: Не переворачивать 2: Использовать свойство драйвера LineSwapBytes 3: Использовать настройки модели Используется методами: [PrintBarcodeLine](Methods#group___base_methods_1ga5a19e7e0593b11752c67db3ed75acf63), [PrintLine](Methods#group___base_methods_1ga822f62333ad62e9e0bc861a12da07f9f)

Методы доступа: [Get_SwapBytesMode](Getters_Setters#group___properties_1ga6dcad3b91cf01fd8f18426614a8c9915), [Set_SwapBytesMode](Getters_Setters#group___properties_1ga3b920471f32c0110a5b1eb02a39db662)

####  uint32_t SysAdminPassword<a name="group___properties_1gad42a337ed27635456e0329b2836ea2fa"></a> 

Пароль системного администратора.

Используется для отмены чека администратором и используется инициализации полей, таблиц, закрытых паролем сист. администратора

Методы доступа: [Get_SysAdminPassword](Getters_Setters#group___properties_1ga76e909d3cdaf38f55f8636fd83695941), [Set_SysAdminPassword](Getters_Setters#group___properties_1ga1c5b39914793bc5a024098b19d0443ff)

Используется методами: [SysAdminCancelCheck](Methods#group___base_methods_1ga2a018a7ab6cb289b1af74fb2048a6e76), службой EoD 

**See also**: [AutoEoD](#group___properties_1gae17ff90b0d20fbdac4f125047c20744d)

####  std::string TableName<a name="group___properties_1gaef22f403b4d48bf4bf7b733ab4e65279"></a>  

Название таблицы

Наименование внутренней таблицы настроек ККМ – строка символов в кодировке WIN1251.

Возможные значения см [TableNumber](#group___properties_1gad68b86360e0bb5c873486657593dc0d2)

Используется методами: [GetTableStruct](Methods#group___base_methods_1ga13f81d22b3c18b32d548884355cf1c51)

Методы доступа: [Get_TableName](Getters_Setters#group___properties_1ga57eafab1840eff2b55fdfeffda92d4e3)

####  int TableNumber<a name="group___properties_1gad68b86360e0bb5c873486657593dc0d2"></a> 

Номер таблицы

Номер внутренней таблицы настроек ККМ. В зависимости в ККМ может быть до 15 таблиц настроек:

Номер таблицы TableNumber  |Название таблицы – TableName
--------- | ---------
1  |Тип и режимы кассы
2  |Пароли кассиров и администраторов
3  |Таблица перевода времени
4  |Текст в чеке
5  |Наименования типов оплаты
6  |Налоговые ставки
7  |Наименования отделов
8  |Настройка шрифтов
9  |Таблица формата чека
10  |Конфигурация подкладного документа
11  |Межстрочные интервалы подкладного документа
12  |Настройки стандартного фискального подкладного документа
13  |Стандартная операция на подкладном документе
14  |Стандартное закрытие чека на подкладном документе
15  |Стандартная скидка/ надбавка на подкладном документе

Используется методами: [WriteTable](Methods#group___base_methods_1ga83df009f846e41e399a47f4e2c843a97), [ReadTable](Methods#group___base_methods_1ga892e4751efdb0742f50ffa2482f60729), [GetTableStruct](Methods#group___base_methods_1ga13f81d22b3c18b32d548884355cf1c51), [GetFieldStruct](Methods#group___base_methods_1ga972c0449b7ae038a540f1b4ac7b77887).

Методы доступа: [Get_TableNumber](Getters_Setters#group___properties_1gae230d50f205516af75a21e2ae30952f0), [Set_TableNumber](Getters_Setters#group___properties_1ga63987b5e89ef500067b1882bbd7ec206)

####  int TagID<a name="group___properties_1ga279fcccff50e14570aa7c10f8ec3d831"></a> 

Идентификатор STLV-тега

Методы доступа: [Get_TagID](Getters_Setters#group___properties_1ga373bc9f47cf89800f6c29d9d66b25b44), [Set_TagID](Getters_Setters#group___properties_1gad02e97ad06dd6017c22623dad3d5e18a)

Используется методами: [FNAddTag](Methods#group___base_methods_1ga6cd9c7ec9a5216b1bf9bec08fa084752), [FNBeginSTLVTag](Methods#group___base_methods_1ga82f011841669c7750f3a478904fabc35)

Модифицируется методами: [FNBeginSTLVTag](Methods#group___base_methods_1ga82f011841669c7750f3a478904fabc35)

####  int TagNumber<a name="group___properties_1gabe8221e301f5a8f0a240ba10de05ed5f"></a> 

Номер тега

Номер тега согласно документу ФНС “Форматы фискальных документов”.

Методы доступа: [Get_TagNumber](Getters_Setters#group___properties_1ga9616e5a9e843d99832d00a1929cee91d), [Set_TagNumber](Getters_Setters#group___properties_1ga9ea72f8faafd752adb331dafad842d36)

Используется методами: [FNAddTag](Methods#group___base_methods_1ga6cd9c7ec9a5216b1bf9bec08fa084752), [FNSendTag](Methods#group___base_methods_1ga9e5c46c7c8a5d615bc18b2999180c050), [FNBeginSTLVTag](Methods#group___base_methods_1ga82f011841669c7750f3a478904fabc35)

####  int TagType<a name="group___properties_1ga9d13eb74d5ea42cb2e3a14a7f2ee1822"></a>  

Тип тега

Может принимать одно из следующих значений:

* ttByte = 0. Тип Byte

* ttUint16 = 1. Тип Uint16

* ttUint32 = 2. Тип UInt32

* ttVLN = 3. Тип VLN

* ttFVLN = 4. Тип FVLN

* ttBitMask = 5. Тип "битовое поле"

* ttUnixTime = 6. Тип "время"

* ttString = 7. Тип "строка".

Методы доступа: [Get_TagType](Getters_Setters#group___properties_1gab62c46ccf8396992f8e9791d46faa9e8), [Set_TagType](Getters_Setters#group___properties_1ga9b8699bbf3314eab287c70d73bee9e5f)

Используется методами: [FNAddTag](Methods#group___base_methods_1ga6cd9c7ec9a5216b1bf9bec08fa084752)

####  std::string TagValueBin<a name="group___properties_1gaad248f6356391a221b66b26ab437540e"></a>  

Значение тега с бинарными данными

Используется для типа TagType ttVLN, ttBitMask.

Методы доступа: [Get_TagValueBin](Getters_Setters#group___properties_1gafa2a0845271834d9d1ca4cd970e83412), [Set_TagValueBin](Getters_Setters#group___properties_1ga8cfd71430f516b538ed12707263a2fed)

Используется методами: [FNAddTag](Methods#group___base_methods_1ga6cd9c7ec9a5216b1bf9bec08fa084752)

####  std::time_t TagValueDateTime<a name="group___properties_1ga85f591e34184b62d10463f943706c40a"></a>  

Значение тега с датой и временем

Используется для TagType ttUnixType.

Методы доступа: [Get_TagValueDateTime](Getters_Setters#group___properties_1ga92a9d8064f491be0b46e09ed0c8c5544), [Set_TagValueDateTime](Getters_Setters#group___properties_1gaeafbcbf3b5abc81d36fd2b04ed856153)

Используется методами: [FNAddTag](Methods#group___base_methods_1ga6cd9c7ec9a5216b1bf9bec08fa084752)

####  double TagValueFVLN<a name="group___properties_1gaec5ab07f394d955b02af1409214e2e66"></a>  

Значение тега с плавающей запятой

Используется для TagType ttFVLN.

Методы доступа: [Get_TagValueFVLN](Getters_Setters#group___properties_1ga45d38b374d9bbb950316244a4a78be55), [Set_TagValueFVLN](Getters_Setters#group___properties_1ga4565535a4c1a760b7e7dc9cf3d89ae67)

Используется методами: [FNAddTag](Methods#group___base_methods_1ga6cd9c7ec9a5216b1bf9bec08fa084752)

####  int TagValueInt<a name="group___properties_1ga2225c0cc66cd59ff7ae4e3311c98deff"></a>  

Значение целочисленного тега

Используется для следующих типов TagType: ttByte, ttUint16, ttUint32.

Методы доступа: [Get_TagValueInt](Getters_Setters#group___properties_1gab68b7b944846a224271176e192c4bf10), [Set_TagValueInt](Getters_Setters#group___properties_1ga03289ce024bad1f34db088cfe919518b)

Используется методами: [FNAddTag](Methods#group___base_methods_1ga6cd9c7ec9a5216b1bf9bec08fa084752)

####  int TagValueLength<a name="group___properties_1gab98ffdfbf5de1d6531ef117740378f21"></a> 

Количество байт длины значения тега

Используется для типов TagType: ttVLN, ttFVLN, ttBitMask.

Методы доступа: [Get_TagValueLength](Getters_Setters#group___properties_1ga7a278e144ec6c4cadc9adb1d7e525542), [Set_TagValueLength](Getters_Setters#group___properties_1ga9c28fae24285fabfda82cabd1e36bc8c)

Используется методами: [FNAddTag](Methods#group___base_methods_1ga6cd9c7ec9a5216b1bf9bec08fa084752)

####  std::string TagValueStr<a name="group___properties_1gad7a895238bbb2dc60630f7f1107f9ce2"></a>  

Строковое значение тега

Используется для типа TagType ttString.

Методы доступа: [Get_TagValueStr](Getters_Setters#group___properties_1gaab4c901af6db85089b25d91716590363), [Set_TagValueStr](Getters_Setters#group___properties_1ga5dfdc0ee8946c96ffb5e0fb644039008)

Используется методами: [FNAddTag](Methods#group___base_methods_1ga6cd9c7ec9a5216b1bf9bec08fa084752)

####  int Tax1<a name="group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1"></a>  

Налог1.

Первый номер налоговой группы.

В ККТ с ФН может использоваться только одна налоговая ставка на позицию. Свойство может принимать следующие значения:

Значение  |Налоговая ставка
--------- | ---------
0  |БЕЗ НДС
1  |НДС 18%
2  |НДС 10%
3  |НДС 0%
4  |БЕЗ НДС
5  |НДС 18/118
6  |НДС 10/110

Используется методами: [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Tax1](Getters_Setters#group___properties_1gab33b88e3b93f7b828c832f37730fcf12), [Set_Tax1](Getters_Setters#group___properties_1ga4f4c9959859016589f14cf8f96a34049)

####  int Tax2<a name="group___properties_1gab3463493b1f908451766ff50536680c2"></a>  

Налог2.

Второй номер налоговой группы.

Диапазон значений: 0..4 (0 – нет налоговой группы).

В онлайн-ККТ не используется

Используется методами: [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Tax2](Getters_Setters#group___properties_1ga710f84994aaa922f49c44eee3e4b45dd), [Set_Tax2](Getters_Setters#group___properties_1gab66b648e83fe16ca77e5d4ebbdaee96f)

####  int Tax3<a name="group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea"></a>  

Налог3.

Третий номер налоговой группы.

Диапазон значений: 0..4 (0 – нет налоговой группы).

В онлайн-ККТ не используется

Используется методами: [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Tax3](Getters_Setters#group___properties_1gab8d3e13727b5cf16fe760783a4922887), [Set_Tax3](Getters_Setters#group___properties_1ga14808f9a660854e6840afd8fc319505a)

####  int Tax4<a name="group___properties_1ga12902f137b37325f78b19a17f9b5b1a8"></a>  

Налог4.

Четвертый номер налоговой группы.

Диапазон значений: 0..4 (0 – нет налоговой группы).

В онлайн-ККТ не используется

Используется методами: [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6)

Методы доступа: [Get_Tax4](Getters_Setters#group___properties_1ga43fc964be265cb2987c6b22481ca0af7), [Set_Tax4](Getters_Setters#group___properties_1ga5f382aabdb8a7d6ead7b7929a22a0515)

####  int TaxType<a name="group___properties_1ga9d77bd41c785a8738cb015c4824b342f"></a> 

Код налогообложения

Код системы налогообложения.

Битовое поле.

Бит5 - Бит0  |значение  |система налогообложения
--------- | --------- | ---------
000001  |1  |основная
000010  |2  |упрощенная система налогообложения доход
000100  |4  |упрощенная система налогообложения доход минус расход
001000  |8  |единый налог на вмененный доход
010000  |16  |единый сельскохозяйственный налог
100000  |32  |патентная система налогообложения

Методы доступа: [Get_TaxType](Getters_Setters#group___properties_1gac3c3f120f4ac844c7b72b60391168cda), [Set_TaxType](Getters_Setters#group___properties_1ga63e194afcdbf75342132044906404493)

Используется методами: [FNBuildRegistrationReport](Methods#group___base_methods_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2), [FNBuildCorrectionReceipt2](Methods#group___base_methods_1gaee9e3360c562ab9b43163bc42e9a61bf), [FNBuildReregistrationReport](Methods#group___base_methods_1ga7a7bcd34b156c9fa1cf785b7cf1a4f02), [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b),

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b), [FNGetFiscalizationResult](Methods#group___base_methods_1ga537b79f46b795e8b77a41d85c669f45a).

####  int64_t TaxValue<a name="group___properties_1ga1614328b324a50e74b7601e2255e84af"></a>  

Сумма налога

Методы доступа: [Get_TaxValue](Getters_Setters#group___properties_1ga36cba06c9bee04d010a1e0ccc8773704), [Set_TaxValue](Getters_Setters#group___properties_1gaef8f173076a7b9815df6b1d6da39fdc3)

Используется методами: [FNOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4)

####  int64_t TaxValue1<a name="group___properties_1gaab81feb3f7dad4d277ae24ba9858caa9"></a>  

Значение налога 1.

Методы доступа: [Get_TaxValue1](Getters_Setters#group___properties_1gaf455b811a3fcebf3838b93a84f41347f), [Set_TaxValue1](Getters_Setters#group___properties_1ga13c93bfbf70d6058008a9d517def6748)

Используется методами: [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b)

####  int64_t TaxValue2<a name="group___properties_1ga2338801f6d30e903009b377c7ff15e38"></a>  

Значение налога 2.

Методы доступа: [Get_TaxValue2](Getters_Setters#group___properties_1ga486ee51cbd8bc4370fea7be579783c13), [Set_TaxValue2](Getters_Setters#group___properties_1ga5605a558b2fa0a48b55ffbc2c9ceba70)

Используется методами: [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b)

####  int64_t TaxValue3<a name="group___properties_1ga91a8e70fcf9f598a3ad6608f6119bc00"></a> 

Значение налога 3.

Методы доступа: [Get_TaxValue3](Getters_Setters#group___properties_1gad3732e04ce135741bd45c51890f57417), [Set_TaxValue3](Getters_Setters#group___properties_1gaf52dea3048c70224b3a6e7a922ba0ecf)

Используется методами: [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b)

####  int64_t TaxValue4<a name="group___properties_1gaf97f61e092455223ca53ee90bceb9a1f"></a> 

Значение налога 4.

Методы доступа: [Get_TaxValue4](Getters_Setters#group___properties_1ga7f686ffa12bef2b7618b6a95c1f935d1), [Set_TaxValue4](Getters_Setters#group___properties_1ga0aa0e971164accb572b9a4b654e16c30)

Используется методами: [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b)

####  int64_t TaxValue5<a name="group___properties_1ga4245895b0baa243241ce9dbde46c956f"></a> 

Значение налога 5.

Методы доступа: [Get_TaxValue5](Getters_Setters#group___properties_1ga48b604c7220a4367c05e33f60363180d), [Set_TaxValue5](Getters_Setters#group___properties_1ga7324989f1453b993d905fba3a51074b2)

Используется методами: [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b)

####  int64_t TaxValue6<a name="group___properties_1gaab60ad9b855484028103df3b7d05801d"></a> 

Значение налога 6.

Методы доступа: [Get_TaxValue6](Getters_Setters#group___properties_1gae65359ae190abd33be506b8bd74f620d), [Set_TaxValue6](Getters_Setters#group___properties_1ga847b92ae50bd67c831309fa4eea16897)

Используется методами: [FNCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b)

####  bool TaxValueEnabled<a name="group___properties_1gab43c70068f2161777d97b26b7b586c52"></a>  

Значение налога1 вкл

Признак самостоятельного расчета суммы налога.

Методы доступа: [Get_TaxValueEnabled](Getters_Setters#group___properties_1gaa52339cbaefec6f349874146ac234e63), [Set_TaxValueEnabled](Getters_Setters#group___properties_1gab8fbc1098c10b75cd0fb13424acb6a5c)

Используется методами: [FNOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4)

####  int TCPPort<a name="group___properties_1ga166035cf8962a2b2f63580742cb94dd6"></a>  

Порт TCP.

Номер порта TCP при подключении к ККТ по TCP.

Допустимые значения: 1…65535.

Методы доступа: [Get_TCPPort](Getters_Setters#group___properties_1gaf20154350d0600d36f40eda7f6cf51a3), [Set_TCPPort](Getters_Setters#group___properties_1ga65644a5bca362be0812f0219b480173d)

Используется методами: [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)

####  std::time_t Time<a name="group___properties_1gab79182d92947d482f5416b0869d8ca96"></a>  

Время

Внутреннее время ККМ.

Используется методами: [SetTime](Methods#group___base_methods_1gabc5912679480004833dd4efa61902e0a)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc), [FNGetStatus](Methods#group___base_methods_1ga418dd0cce3e90b2749015b64a0375bb9), [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b), [FNGetInfoExchangeStatus](Methods#group___base_methods_1gae08201b0bfd846525bf5e2153dfc097a), [FNGetOFDTicketByDocNumber](Methods#group___base_methods_1gaf52a8047a08dcb827583fcb95cd4f112),[FNGetFiscalizationResult](Methods#group___base_methods_1ga537b79f46b795e8b77a41d85c669f45a), [FNGetFiscalizationResultByNumber](Methods#group___base_methods_1ga2388c9d8c31864c7b169dc27689aa708)

Методы доступа: [Get_Time](Getters_Setters#group___properties_1ga3fae4876b161c65bfd89082b7978165e), [Set_Time](Getters_Setters#group___properties_1gad943925e34a69e4a3a19ecd24d215151)

####  std::time_t Time2<a name="group___properties_1gaae83c7d5b17dc251e6d2a16b11bbe609"></a>  

Время2.

Время первого неподтвержденного документа.

Методы доступа: [Get_Time2](Getters_Setters#group___properties_1gaef269e9958b5ce98146a5c6393d38f3e), [Set_Time2](Getters_Setters#group___properties_1gaae6b61fd5a0fe7a1de1bb2e6dd581903)

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b)

####  int Timeout<a name="group___properties_1gaff72342cdd17b70e3492fea137e098a2"></a> 

Тайм-аут приема байта

Используется методами: [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)

Методы доступа: [Get_Timeout](Getters_Setters#group___properties_1ga5b9f6a3cf3d960f459fcfc4d85f5ac2d), [Set_Timeout](Getters_Setters#group___properties_1gab79a209b9ad310a18dd85308bf3a2090)

####  std::string TimeStr<a name="group___properties_1gaf1b548156a331805cb75ad375a9c01ef"></a>  

Время cтрока

Строковое представление свойства [Time](#group___properties_1gab79182d92947d482f5416b0869d8ca96)

Методы доступа: [Get_TimeStr](Getters_Setters#group___properties_1ga7b4c3d230b87ec950f25e79ffb3ccb7f), [Set_TimeStr](Getters_Setters#group___properties_1gaefa193f1e5b85556f395ed3f698961e6)

Используется методами: [SetTime](Methods#group___base_methods_1gabc5912679480004833dd4efa61902e0a)

Модифицируется методами: [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc)

#### std::vector< uint8_t > TLVData<a name="group___properties_1ga6af40dabb609ba89f9a173f0c09ff563"></a>  

Данные TLV.

Данные документа ФН в формате TLV (согласно документу ФНС «Форматы фискальных документов»).
Например, чтобы передать тэг 1008 «адрес покупателя» со значением 12345678 следует записать в TLVData следующую последовательность байт:
F0h 03h 08h 00h 31h 32h 33h 34h 35h 36h 37h 38h 
,где F0h 03h – код тэга, 08h 00h – длина сообщения.

Методы доступа: [Get_TLVData](Getters_Setters#group___properties_1ga8024efd4b18e57e8833e336d697c22d6), [Set_TLVData](Getters_Setters#group___properties_1gaa51dd8f227697ea5d9e59fee6cb9e3ef)

Используется методами: [FNSendTLV](Methods#group___base_methods_1gaf50ce7dab01716c3e031b4f97e2f3371), [FNSendTLVOperation](Methods#group___base_methods_1gab886c26fbb73ec0e2f2bd52f721e9f51)

Модифицируется методами: [FNSendSTLVTag](Methods#group___base_methods_1gae8d1b91626f7e426c133af6f8201addb), [FNReadFiscalDocumentTLV](Methods#group___base_methods_1gaf1ad11df2180d0b4752f72d8fde26f9b), [FNSendSTLVTagOperation](Methods#group___base_methods_1ga4ff3471a603ce6e63a261af55c312289)

####  std::string TransferBytes<a name="group___properties_1ga2544be7b682bacc0635b22e9d850db91"></a>  

Посылаемые байты

Последовательность байтов, посылаемая от хоста в ККТ и обратно. Должна соответствовать формату сообщения обмена ККТ с хостом:

* Байт 0: признак начала сообщения STX;

* Байт 1: длина сообщения (N) – ДВОИЧНОЕ число. В длину сообщения не включаются байты 0, LRC и этот байт;

* Байт 2: код команды или ответа – ДВОИЧНОЕ число;

* Байты 3 – (N + 1): параметры, зависящие от команды (могут отсутствовать)

Используется методами: [ExchangeBytes](Methods#group___base_methods_1ga3cc822739a36fc4ea2027dc435c44dcb)

Модифицируется методами: [ExchangeBytes](Methods#group___base_methods_1ga3cc822739a36fc4ea2027dc435c44dcb)

Методы доступа: [Get_TransferBytes](Getters_Setters#group___properties_1ga4019d6487ad3b41e081fd922ed44831e), [Set_TransferBytes](Getters_Setters#group___properties_1gab50b8e290ad9de7abe54aa41d6acc454)

####  bool TypeOfLastEntryFM<a name="group___properties_1ga17c9da66f4d43c074e436b9226365237"></a> 

Тип последней записи ФП

Признак типа последней записи, сделанной в ФП: TRUE – последняя запись в ФП – сменный итог, FALSE – последняя запись в ФП – фискализация (перерегистрация).

Модифицируется методами: [GetLastFMRecordDate](Methods#group___base_methods_1ga9f6aafc407213c9ea3f282f47eabac58)

Методы доступа: [Get_TypeOfLastEntryFM](Getters_Setters#group___properties_1ga67f7b25b14d9c366015f69c9f41a2421)

####  bool TypeOfSumOfEntriesFM<a name="group___properties_1ga15bf4da50ad8b73df6b8e524701b0779"></a>  

Тип суммы записей ФП

Признак суммы записей ФП: TRUE – сумма записей после последней перерегистрации, FALSE – сумма всех записей.

Используется методами: [GetFMRecordsSum](Methods#group___base_methods_1ga658abe1e10326e129037ff9154cd2676)

Методы доступа: [Get_TypeOfSumOfEntriesFM](Getters_Setters#group___properties_1ga0830fe58619f315aee30c8ffe8d03b68), [Set_TypeOfSumOfEntriesFM](Getters_Setters#group___properties_1ga1a604f4c0aa80e66c34753263f3a119d)

####  int UCodePage<a name="group___properties_1gafdb1c7155b329a55fc5d748d21fb8c69"></a> 

Кодовая страница

Кодовая страница, используемая устройством. Может принимать значения:

* 0 – русский язык,

* 1 – английский язык,

* 2 – эстонский язык,

* 3 – грузинский язык.

Модифицируется методами: [GetDeviceMetrics](Methods#group___base_methods_1ga2bd1f80e9edacb28abc8d5084437dc12)

Методы доступа: [Get_UCodePage](Getters_Setters#group___properties_1ga6190c3310ee251ce87e3c54ef87a679e)

####  std::string UDescription<a name="group___properties_1ga24f47dd70f42fa150d3c86b7e5e563a8"></a>  

Название устройства

См. «Таблица идентификации устройств».

Модифицируется методами: [GetDeviceMetrics](Methods#group___base_methods_1ga2bd1f80e9edacb28abc8d5084437dc12)

Методы доступа: [Get_UDescription](Getters_Setters#group___properties_1ga76e38905066b9f404c2fb9890507f6a2)

####  int UMajorProtocolVersion<a name="group___properties_1gadf85fa929a78d9a159581ede8d44410c"></a>  

Версия протокола

Версия протокола связи с ПК, используемая устройством (см. «Таблица идентификации устройств»).

Модифицируется методами: [GetDeviceMetrics](Methods#group___base_methods_1ga2bd1f80e9edacb28abc8d5084437dc12)

Методы доступа: [Get_UMajorProtocolVersion](Getters_Setters#group___properties_1ga998454645532b4a93f56df071e5cedc6)

####  int UMajorType<a name="group___properties_1ga1a25392080f3d6898d7a8f003c2b8954"></a> 

Тип устрйоства

Тип устройства, подключенного к установленному в драйвере COM-порту (см. «Таблица идентификации устройств»).

Модифицируется методами: [GetDeviceMetrics](Methods#group___base_methods_1ga2bd1f80e9edacb28abc8d5084437dc12)

Методы доступа: [Get_UMajorType](Getters_Setters#group___properties_1gaf3ca0b945839d7e9eb540c6cca01348b)

####  int UMinorProtocolVersion<a name="group___properties_1ga3c466baf35a25fe4ae39e09863598263"></a>  

Подверсия протокола

Подверсия протокола связи с ПК, используемая устройством (см. «Таблица идентификации устройств»).

Модифицируется методами: [GetDeviceMetrics](Methods#group___base_methods_1ga2bd1f80e9edacb28abc8d5084437dc12)

Методы доступа: [Get_UMinorProtocolVersion](Getters_Setters#group___properties_1gaf271636d425340a134cff72eab91eb06)

####  int UMinorType<a name="group___properties_1ga7d0cfe2ce2667717908baeddccb08c09"></a>  

Подтип устройства

Подтип устройства подключенного к установленному в драйвере COM-порту (см. «Таблица идентификации устройств»).

Модифицируется методами: [GetDeviceMetrics](Methods#group___base_methods_1ga2bd1f80e9edacb28abc8d5084437dc12)

Методы доступа: [Get_UMinorType](Getters_Setters#group___properties_1ga15478c5217999249aed55119706bc8de)

####  int UModel<a name="group___properties_1ga62703cf9187afe6acfdbc2e90c97d185"></a>  

Модель устройства

Модель устройства подключенного к установленному в драйвере COM-порту (см. «Таблица идентификации устройств»).

Модифицируется методами: [GetDeviceMetrics](Methods#group___base_methods_1ga2bd1f80e9edacb28abc8d5084437dc12)

Методы доступа: [Get_UModel](Getters_Setters#group___properties_1gaed134173455ae731a7ae95cfa2c06b01)

####  bool UseIPAddress<a name="group___properties_1ga4f6e6c91a01d4ea7977c718222d278b3"></a> 

Использовать IP адрес

При подключении использовать IP адрес ККТ.
Если True, при подключении будет использоваться свойство IPAddress, в противном случае будет использоваться свойство ComputerName.

Методы доступа: [Get_UseIPAddress](Getters_Setters#group___properties_1gaef9fbba3aeffff7bd86d88f3f76bfc81), [Set_UseIPAddress](Getters_Setters#group___properties_1ga5634698b0247aaa78fdd3adeaee1b141)

Используется методами: [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)

####  bool UseJournalRibbon<a name="group___properties_1ga388b9d3758d551e62bf07a981ae564ab"></a>  

Использовать ленту операционного журнала

Признак операции с лентой операционного журнала.
FALSE – не производить операцию над лентой операционного журнала, TRUE – производить операцию над лентой операционного журнала.

Применяется в ККТ с двумя принтерами, в которых операционный журнал печается на одном из принтеров.

Используется методами: [FeedDocument](Methods#group___base_methods_1ga5c6d2905f7949dbaf8013beb99fc19d4), [PrintString](Methods#group___base_methods_1ga0d640642449312dabb64a9387d69b062), [PrintWideString](Methods#group___base_methods_1ga725eaca6dddeb76eb900288ddde19cb4)

Методы доступа: [Get_UseJournalRibbon](Getters_Setters#group___properties_1ga4fbc088afd9829150edb81f014224953), [Set_UseJournalRibbon](Getters_Setters#group___properties_1ga9dea57fa983d3581fc4573c8fad6cb33)

####  bool UseReceiptRibbon<a name="group___properties_1ga68f90c0a96ac48b90b078d1a02bb47b9"></a> 

Использовать чековую ленту

Признак операции с чековой лентой.
FALSE – не производить операцию над чековой лентой, TRUE – производить операцию над чековой лентой.

Используется методами: [FeedDocument](Methods#group___base_methods_1ga5c6d2905f7949dbaf8013beb99fc19d4), [PrintString](Methods#group___base_methods_1ga0d640642449312dabb64a9387d69b062), [PrintWideString](Methods#group___base_methods_1ga725eaca6dddeb76eb900288ddde19cb4)

Методы доступа: [Get_UseReceiptRibbon](Getters_Setters#group___properties_1ga17643de1d0abf1759fb36fa951059f03), [Set_UseReceiptRibbon](Getters_Setters#group___properties_1ga0a876d61309a504789e9cec6107c1e3c)

####  bool UseSlipDocument<a name="group___properties_1gaaf34291bc156ce429d52a6d11c4a39d3"></a>  

Использовать подкладной документ

Признак операции с подкладным документом.
FALSE – не производить операцию над подкладным документом, TRUE – производить операцию над подкладным документом.

Применяется в ККТ с принтером подкладного документа.

Используется методами: [FeedDocument](Methods#group___base_methods_1ga5c6d2905f7949dbaf8013beb99fc19d4)

Методы доступа: [Get_UseSlipDocument](Getters_Setters#group___properties_1ga80c01d4895faf532568743c00345cbc2), [Set_UseSlipDocument](Getters_Setters#group___properties_1gafe514b540b7289f2a33b7b30b3bc18e6)

####  int ValueOfFieldInteger<a name="group___properties_1ga05a9bf198ba74a0e9a073c6b1b98a950"></a>  

Значение поля целое

Значение поля внутренней таблицы настроек ККМ, если данное поле типа BIN (числовое)(см. свойство [FieldType](#group___properties_1gac4606d6530ecebd5a3ef1ce16b195a37)).

Диапазон значений: минимальное – см. свойство [MINValueOfField](#group___properties_1ga741a2b3527352092cbf617f4061fcf59), максимальное – см. свойство [MAXValueOfField](#group___properties_1ga74cddf11c0452fe8becf520cb21078cb).

Используется методами: [WriteTable](Methods#group___base_methods_1ga83df009f846e41e399a47f4e2c843a97)

Модифицируется методом: [ReadTable](Methods#group___base_methods_1ga892e4751efdb0742f50ffa2482f60729)

Методы доступа: [Get_ValueOfFieldInteger](Getters_Setters#group___properties_1gafc4b11d4a6cc97f33a39d9646338b220), [Set_ValueOfFieldInteger](Getters_Setters#group___properties_1gacc298474ec569f7852b9b41f30d6b73b)

####  std::string ValueOfFieldString<a name="group___properties_1ga1fdc714fb8b2e2b9bcbb46693df3f0b7"></a>  

Значение поля строка

Значение поля внутренней таблицы настроек ККМ, если данное поле типа CHAR (строка) (см. свойство [FieldType](#group___properties_1gac4606d6530ecebd5a3ef1ce16b195a37)).

Используется методами: [WriteTable](Methods#group___base_methods_1ga83df009f846e41e399a47f4e2c843a97)

Модифицируется методом: [ReadTable](Methods#group___base_methods_1ga892e4751efdb0742f50ffa2482f60729)

Методы доступа: [Get_ValueOfFieldString](Getters_Setters#group___properties_1gae6c31861a80b31b511ca65c8b2d3cb93), [Set_ValueOfFieldString](Getters_Setters#group___properties_1ga10316f08b6afc7700e137688d2a2ef45)

#### int ValueOfFunctionInteger<a name="group___properties_1ga57f9af4b51bc01456abc36c73004ea35"></a>  

Значение фунции устройства, в зависимости от свойства

Модифицируется методом:[GetDeviceFunction](Methods_programming#group___programming_1gab37e3173f41c4b596e4ea4468749f5bb)

Методы доступа:[Get_ValueOfFunctionInteger](Getters_Setters#group___properties_1ga3b44517a7cdc8f6f8fb3a6bcbeb80447), [Set_ValueOfFunctionInteger](Getters_Setters#group___properties_1ga92651e37c6887be63642b64edd424d66)

#### std::string ValueOfFunctionString<a name="group___properties_1gac511c370e60605a9eb1ae2de9db2b23f"></a>  

Значение функции устройства строковое

Модифицируется методом:[GetDeviceFunction](Methods_programming#group___programming_1gab37e3173f41c4b596e4ea4468749f5bb)

Методы доступа:[Get_ValueOfFunctionString](Getters_Setters#group___properties_1gaee352cf7a079e5c7b45399dd09a459e1), [Set_ValueOfFunctionString](Getters_Setters#group___properties_1ga9bb75432cb1ce9896e56df95280aefb2)

####  int WaitForPrintingDelay<a name="group___properties_1gae78871457f286240fde576cd9be0602a"></a> 

Задержка ожидания печати.

Задержка в мс. Значение по умолчанию: 1000.

Используется методом: [WaitForPrinting](Methods#group___base_methods_1ga932a7701315c342a59dd7c065a3a9dbc)

Методы доступа: [Get_WaitForPrintingDelay](Getters_Setters#group___properties_1gafc44f205861e6d2305e56a9d45d40092), [Set_WaitForPrintingDelay](Getters_Setters#group___properties_1ga0b1816077818e19c7718c27b0d06514f)

####  int WorkMode<a name="group___properties_1ga74ca576dec504e454333aacb1bd40f1f"></a> 

Режим работы

Битовое поле

Бит5 - Бит0  |Режим работы
--------- | ---------
000001  |шифрование
000010  |автономный режим
000100  |автоматический режим
001000  |применение в сфере услуг
010000  |режим БСО
100000  |применение в Интернет

Методы доступа: [Get_WorkMode](Getters_Setters#group___properties_1ga96d8dd653e64a429455ac1ff47ed035d), [Set_WorkMode](Getters_Setters#group___properties_1gae3c568f3eca67394a118ef6836073a97)

Используется методами: [FNBuildRegistrationReport](Methods#group___base_methods_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2), [FNBuildReregistrationReport](Methods#group___base_methods_1ga7a7bcd34b156c9fa1cf785b7cf1a4f02).

Модифицируется методами: [FNFindDocument](Methods#group___base_methods_1gae7906b54aaa3652f94023519df8b456b), [FNGetFiscalizationResultByNumber](Methods#group___base_methods_1ga2388c9d8c31864c7b169dc27689aa708), [FNGetFiscalizationResult](Methods#group___base_methods_1ga537b79f46b795e8b77a41d85c669f45a).
## Методы, служащие для получения и изменения различной информации из ФР

 Members&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Descriptions                      
--------------------------------|---------------------------------------------
`public int `[`FNBeginCloseFiscalMode`](#group___information_1ga1a88292e807bc154aeeac23ec1cf718b)`()`            | Начать закрытие фискального режима.
`public int `[`FNCloseFiscalMode`](#group___information_1gadfa7f174b091ae36eaa03c3262b977b5)`()`            | Закрыть фискальный режим ФН.
`public int `[`FNFindDocument`](#group___information_1gae7906b54aaa3652f94023519df8b456b)`()`            | Найти документ ФН.
`public int `[`FNGetCurrentSessionParams`](#group___information_1gab5f986b429ca1fb4cfe80ba039cd5fcf)`()`            | Получить параметры текущей смены ФН.
`public int `[`FNGetDocumentAsString`](#group___information_1gab312593abe7ee165aa1dc31fb3687954)`()`            | Получить документ из ФН в виде текста.
`public int `[`FNGetExpirationTime`](#group___information_1ga0a06ef026f668f2f3730024aa5c46d0e)`()`            | Запросить срок действия ФН.
`public int `[`FNGetFiscalizationResult`](#group___information_1ga537b79f46b795e8b77a41d85c669f45a)`()`            | Запросить итоги фискализации ФН.
`public int `[`FNGetFiscalizationResultByNumber`](#group___information_1ga2388c9d8c31864c7b169dc27689aa708)`()`            | Запрос итогов фискализации ФН по номеру.
`public int `[`FNGetInfoExchangeStatus`](#group___information_1gae08201b0bfd846525bf5e2153dfc097a)`()`            | Получить статус информационного обмена.
`public int `[`FNGetNonClearableSumm`](#group___information_1ga57454a08a54ab2a52b9e092b20260a02)`()`            | Получить необнуляемые суммы в ФН.
`public int `[`FNGetOFDTicketByDocNumber`](#group___information_1gaf52a8047a08dcb827583fcb95cd4f112)`()`            | Запрос квитанции о получении данных в ОФД по номеру документа.
`public int `[`FNGetSerial`](#group___information_1ga45653c758f23c4bd7904ff96fc373c75)`()`            | Запросить заводской номер ФН.
`public int `[`FNGetStatus`](#group___information_1ga418dd0cce3e90b2749015b64a0375bb9)`()`            | Запросить состояние ФН.
`public int `[`FNGetUnconfirmedDocCount`](#group___information_1ga5e95b6c58af2ab883e3cda7e4423219c)`()`            | Запрос количества ФД, на которые нет квитанции.
`public int `[`FNGetVersion`](#group___information_1ga4373fd58f03c2c8ba6064aed325b8e34)`()`            | Запросить версию ФН.
`public int `[`FNReadFiscalDocumentTLV`](#group___information_1gaf1ad11df2180d0b4752f72d8fde26f9b)`()`            | Прочитать запрошенный командой [FNRequestFiscalDocumentTLV](#group___information_1ga6bb9bb446177afec0269f5835cbcd919) фискальный документ в формате TLV.
`public int `[`FNRequestFiscalDocumentTLV`](#group___information_1ga6bb9bb446177afec0269f5835cbcd919)`()`            | Запросить фискальный документ в формате TLV для дальнейшего чтения при помощи метода [FNReadFiscalDocumentTLV](#group___information_1gaf1ad11df2180d0b4752f72d8fde26f9b).
`public int `[`FNRequestRegistrationTLV`](#group___information_1gab820838eacede87b89d89aaf8a8e7eb0)`()`            | Запрос параметра открытия ФН.
`public int `[`FNResetState`](#group___information_1ga9c06d66c76791e9e89b4a82f650ab110)`()`            | Сбросить состояние ФН.
`public int `[`GetCashReg`](#group___information_1ga8d3f7652dddf0ee78840f3ac8a315a1b)`()`            | Получить денежный регистр.
`public int `[`GetCashRegEx`](#group___information_1gaeaf42b2f03c221c2d88e82f372ed4ad1)`()`            | Получить денежный регистр доп.
`public int `[`GetOperationReg`](#group___information_1gaf50a485a82d2866f0f9ff3427b1d8d54)`()`            | Получить операционный регистр.
`public int `[`PrintOperationReg`](#group___information_1ga58949da39869aeaf78fcfe1b8ac060a5)`()`            | Печать операционных регистров.

## Members

#### `public int `[`FNBeginCloseFiscalMode`](#group___information_1ga1a88292e807bc154aeeac23ec1cf718b)`()` <a name="group___information_1ga1a88292e807bc154aeeac23ec1cf718b"></a>

Начать закрытие фискального режима.

После вызова данного метода возможна отправка дополнительных TLV-Тегов (согласно документу ФНС «Форматы фискальных документов») при помощи метода FNSendTLV. Далее для завершения закрытия необходимо вызвать метод [FNCloseFiscalMode](#group___information_1gadfa7f174b091ae36eaa03c3262b977b5)

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

#### Returns
Код ошибки

#### `public int `[`FNCloseFiscalMode`](#group___information_1gadfa7f174b091ae36eaa03c3262b977b5)`()` <a name="group___information_1gadfa7f174b091ae36eaa03c3262b977b5"></a>

Закрыть фискальный режим ФН.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

#### Returns
Код ошибки

**See also**: [FNBeginCloseFiscalMode](#group___information_1ga1a88292e807bc154aeeac23ec1cf718b)

#### `public int `[`FNFindDocument`](#group___information_1gae7906b54aaa3652f94023519df8b456b)`()` <a name="group___information_1gae7906b54aaa3652f94023519df8b456b"></a>

Найти документ ФН.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль администратора,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД.

Модифицируемые свойства:

* [OFDTicketReceived](Properties#group___properties_1ga9308989079a8e3e92638c64adff668d4) - получена квитанция из ОФД,

* [DocumentType](Properties#group___properties_1gaac0bfa8c1cdea3a5e9d44e58793663f8) - тип документа,

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - дата документа,

* [Time](Properties#group___properties_1gab79182d92947d482f5416b0869d8ca96) - время документа,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД,

* [FiscalSign](Properties#group___properties_1ga13904644ef4bed7bb13650de7e453896) - фискальный признак,

* [FiscalSignAsString](Properties#group___properties_1ga26eabd86b4ca8d1d04fb94731d661803) - фискальный признак документа в виде строки.

В зависимости от значения свойства DocumentType модифицируются следующие свойства: 1 (Отчет о регистрации)

* [INN](Properties#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) - ИНН,

* [KKTRegistrationNumber](Properties#group___properties_1ga222bf2fe1ebe04dd720ef0d67671d285) - регистрационный номер ККТ,

* [TaxType](Properties#group___properties_1ga9d77bd41c785a8738cb015c4824b342f) - код системы налогообложения,

* [WorkMode](Properties#group___properties_1ga74ca576dec504e454333aacb1bd40f1f) - режим работы,

2(Отчет об открытии смены), 5 (Отчёт о закрытии смены)

* [SessionNumber](Properties#group___properties_1gaf553f965df1812894895877cb4d43da0) - номер смены,

3(Кассовый чек), 4(Бланк строгой отчетности), 31(Кассовый чек коррекции)

* [OperationType](Properties#group___properties_1gac8de020d0736a035e36292c47458858e) - тип операции,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - сумма операции,

6 (Отчет о закрытии фискального накопителя

* [INN](Properties#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) - ИНН,

* [KKTRegistrationNumber](Properties#group___properties_1ga222bf2fe1ebe04dd720ef0d67671d285) - регистрационный номер ККТ,

11 (Отчёт об изменении параметров регистрации)

* [INN](Properties#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) - ИНН,

* [KKTRegistrationNumber](Properties#group___properties_1ga222bf2fe1ebe04dd720ef0d67671d285) - регистрационный номер ККТ,

* [TaxType](Properties#group___properties_1ga9d77bd41c785a8738cb015c4824b342f) - код системы налогообложения,

* [WorkMode](Properties#group___properties_1ga74ca576dec504e454333aacb1bd40f1f) - режим работы,

* [RegistrationReasonCode](Properties#group___properties_1ga01f90fa001f9c26aaa176822b79e13a1) - код причины перерегистрации,

21 (Отчет о состоянии расчетов)

* [Date2](Properties#group___properties_1ga7b6e8b75b8e4dc66cfdd77f2a128f1a1) - дата первого неподтвержденного документа,

* [Time2](Properties#group___properties_1gaae83c7d5b17dc251e6d2a16b11bbe609) - время первого неподтвержденного документа,

* [DocumentCount](Properties#group___properties_1gaf0473f99633d93f45b98a0ea09440ac5) - количетсво неподтвержденных документов.

#### Returns
Код ошибки

#### `public int `[`FNGetCurrentSessionParams`](#group___information_1gab5f986b429ca1fb4cfe80ba039cd5fcf)`()` <a name="group___information_1gab5f986b429ca1fb4cfe80ba039cd5fcf"></a>

Получить параметры текущей смены ФН.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

Модифицируемые свойства:

* [FNSessionState](Properties#group___properties_1ga0431a9a398f15b87ebc5be3bfe399783) - состояние смены,

* [SessionNumber](Properties#group___properties_1gaf553f965df1812894895877cb4d43da0) - номер смены,

* [ReceiptNumber](Properties#group___properties_1ga92a06def2b034c92049049ace2a89f45) - номер чека.

#### Returns
Код ошибки

#### `public int `[`FNGetDocumentAsString`](#group___information_1gab312593abe7ee165aa1dc31fb3687954)`()` <a name="group___information_1gab312593abe7ee165aa1dc31fb3687954"></a>

Получить документ из ФН в виде текста.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД.

* [ShowTagNumber](Properties#group___properties_1ga4338eb757715a10703cedd0e8677e0d7) - Показывать номер тэга.

Модифицируемые свойства:

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - Cтрока с перечислением тегов ФН и их значений, разделенных символами переноса строки

* #StringForPrintingTLVData - Наименование товара

#### Returns
Код ошибки

#### `public int `[`FNGetExpirationTime`](#group___information_1ga0a06ef026f668f2f3730024aa5c46d0e)`()` <a name="group___information_1ga0a06ef026f668f2f3730024aa5c46d0e"></a>

Запросить срок действия ФН.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

Модифицируемые свойства:

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - срок действия ФН,

* [FreeRegistration](Properties#group___properties_1ga874f4db4e827ed2dc7f5f810a910ce31) - оставшееся количество перерегистраций,

* [RegistrationNumber](Properties#group___properties_1gad883d00ab08f0c16eabfbb842524a7d6) - количество регистраций.

#### Returns
Код ошибки

#### `public int `[`FNGetFiscalizationResult`](#group___information_1ga537b79f46b795e8b77a41d85c669f45a)`()` <a name="group___information_1ga537b79f46b795e8b77a41d85c669f45a"></a>

Запросить итоги фискализации ФН.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

Модифицируемые свойства:

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - дата фискализации,

* [Time](Properties#group___properties_1gab79182d92947d482f5416b0869d8ca96) - время фискализации,

* [INN](Properties#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) - ИНН,

* [KKTRegistrationNumber](Properties#group___properties_1ga222bf2fe1ebe04dd720ef0d67671d285) - регистрационный номер ККТ,

* [TaxType](Properties#group___properties_1ga9d77bd41c785a8738cb015c4824b342f) - код системы налогообложения,

* [WorkMode](Properties#group___properties_1ga74ca576dec504e454333aacb1bd40f1f) - режим работы,

* [RegistrationReasonCode](Properties#group___properties_1ga01f90fa001f9c26aaa176822b79e13a1) - код причины перерегистрации,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД фискализации,

* [FiscalSign](Properties#group___properties_1ga13904644ef4bed7bb13650de7e453896) - фискальный признак,

* [FiscalSignAsString](Properties#group___properties_1ga26eabd86b4ca8d1d04fb94731d661803) фискальный признак документа в виде строки.

#### Returns
Код ошибки

#### `public int `[`FNGetFiscalizationResultByNumber`](#group___information_1ga2388c9d8c31864c7b169dc27689aa708)`()` <a name="group___information_1ga2388c9d8c31864c7b169dc27689aa708"></a>

Запрос итогов фискализации ФН по номеру.

Запрос итогов фискализации по номеру фискализации.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [RegistrationNumber](Properties#group___properties_1gad883d00ab08f0c16eabfbb842524a7d6) - номер фискализации.

Модифицируемые свойства:

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - дата фискализации,

* [Time](Properties#group___properties_1gab79182d92947d482f5416b0869d8ca96) - время фискализации,

* [INN](Properties#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) - ИНН,

* [KKTRegistrationNumber](Properties#group___properties_1ga222bf2fe1ebe04dd720ef0d67671d285) - регистрационный номер ККТ,

* [TaxType](Properties#group___properties_1ga9d77bd41c785a8738cb015c4824b342f) - код системы налогообложения,

* [WorkMode](Properties#group___properties_1ga74ca576dec504e454333aacb1bd40f1f) - режим работы,

* [RegistrationReasonCode](Properties#group___properties_1ga01f90fa001f9c26aaa176822b79e13a1) - код причины перерегистрации,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД фискализации,

* [FiscalSign](Properties#group___properties_1ga13904644ef4bed7bb13650de7e453896) - фискальный признак,

* [FiscalSignAsString](Properties#group___properties_1ga26eabd86b4ca8d1d04fb94731d661803) фискальный признак документа в виде строки.

#### Returns
Код ошибки

#### `public int `[`FNGetInfoExchangeStatus`](#group___information_1gae08201b0bfd846525bf5e2153dfc097a)`()` <a name="group___information_1gae08201b0bfd846525bf5e2153dfc097a"></a>

Получить статус информационного обмена.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

Модифицируемые свойства:

* [InfoExchangeStatus](Properties#group___properties_1ga5b8b805fccc5bc42a108cdff8805ed3a) - статус информационного обмена,

* [MessageState](Properties#group___properties_1ga3199f997c149048e5a26e34b69515de6) - состояние чтения сообщения,

* [MessageCount](Properties#group___properties_1gaeba57bd8e6d2f8ed15419c3b498f46b3) - количество сообщений для ОФД,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер документа для ОФД первого в очереди,

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - дата документа для ОФД первого в очереди,

* [Time](Properties#group___properties_1gab79182d92947d482f5416b0869d8ca96) - время документа для ОФД первого в очереди.

#### Returns
Код ошибки

#### `public int `[`FNGetNonClearableSumm`](#group___information_1ga57454a08a54ab2a52b9e092b20260a02)`()` <a name="group___information_1ga57454a08a54ab2a52b9e092b20260a02"></a>

Получить необнуляемые суммы в ФН.

Работает только с онлайн-кассами.

Необнуляемые суммы обновляются после снятия отчета с гашением([PrintReportWithCleaning](Methods_reports#group___reports_1gaff1205a0c87d915ef16fc71eb517e8cb))

Модифицируемые свойства:

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - сумма прихода,

* [Summ2](Properties#group___properties_1gae72561e31be15f48c238c6d405237446) - сумма расхода,

* [Summ3](Properties#group___properties_1ga6aa74e872033dd4becbfb8a7eb10fec8) - сумма возврата прихода,

* [Summ4](Properties#group___properties_1ga1427c65b8ab695dc9acfe81b6ad29a7c) - сумма возврата расхода.

#### Returns
Код ошибки

#### `public int `[`FNGetOFDTicketByDocNumber`](#group___information_1gaf52a8047a08dcb827583fcb95cd4f112)`()` <a name="group___information_1gaf52a8047a08dcb827583fcb95cd4f112"></a>

Запрос квитанции о получении данных в ОФД по номеру документа.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД.

Модифицируемые свойства:

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - дата,

* [Time](Properties#group___properties_1gab79182d92947d482f5416b0869d8ca96) - время,

* [FiscalSignOFD](Properties#group___properties_1gab4bd3b93b20b2ee14fa58281a139117d) - фискальный признак ОФД,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД.

#### Returns
Код ошибки

#### `public int `[`FNGetSerial`](#group___information_1ga45653c758f23c4bd7904ff96fc373c75)`()` <a name="group___information_1ga45653c758f23c4bd7904ff96fc373c75"></a>

Запросить заводской номер ФН.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль администратора.

Модифицируемые свойства:

* [SerialNumber](Properties#group___properties_1gaa32777d960697ab6c945a6501b1827fe) - заводской номер ФН.

#### Returns
Код ошибки

#### `public int `[`FNGetStatus`](#group___information_1ga418dd0cce3e90b2749015b64a0375bb9)`()` <a name="group___information_1ga418dd0cce3e90b2749015b64a0375bb9"></a>

Запросить состояние ФН.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль администратора.

Модифицируемые свойства:

* [FNLifeState](Properties#group___properties_1ga542cac64476ec8a6c18a8fc66f751238) - состояние жизни ФН,

* [FNCurrentDocument](Properties#group___properties_1gaff8cbe3832055db6a57b61026fc97164) - текущий документ ФН,

* [FNDocumentData](Properties#group___properties_1gad5b5c652f08486943e4361a7368c7e67) - данные документа,

* [FNSessionState](Properties#group___properties_1ga0431a9a398f15b87ebc5be3bfe399783) - состояние смены,

* [FNWarningFlags](Properties#group___properties_1ga1fae5eee07e5cda77c47e5d681cf181e) - флаги предупреждения,

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - дата,

* [Time](Properties#group___properties_1gab79182d92947d482f5416b0869d8ca96) - время,

* [SerialNumber](Properties#group___properties_1gaa32777d960697ab6c945a6501b1827fe) - заводской номер ФН,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД.

#### Returns
Код ошибки

#### `public int `[`FNGetUnconfirmedDocCount`](#group___information_1ga5e95b6c58af2ab883e3cda7e4423219c)`()` <a name="group___information_1ga5e95b6c58af2ab883e3cda7e4423219c"></a>

Запрос количества ФД, на которые нет квитанции.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

Модифицируемые свойства:

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - количество неподтверждённых ФД.

#### Returns
Код ошибки

#### `public int `[`FNGetVersion`](#group___information_1ga4373fd58f03c2c8ba6064aed325b8e34)`()` <a name="group___information_1ga4373fd58f03c2c8ba6064aed325b8e34"></a>

Запросить версию ФН.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

Модифицируемые свойства:

* [FNSoftVersion](Properties#group___properties_1ga6ddd6c8f92b8a13b9656fb683c2cc32d) - версия ПО ФН,

* [FNSoftType](Properties#group___properties_1ga6e04a875c107f886f123ae9e5768c295) - тип ПО ФН.

#### Returns
Код ошибки

#### `public int `[`FNReadFiscalDocumentTLV`](#group___information_1gaf1ad11df2180d0b4752f72d8fde26f9b)`()` <a name="group___information_1gaf1ad11df2180d0b4752f72d8fde26f9b"></a>

Прочитать запрошенный командой [FNRequestFiscalDocumentTLV](#group___information_1ga6bb9bb446177afec0269f5835cbcd919) фискальный документ в формате TLV.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

Модифицируемые свойства:

* [TLVData](Properties#group___properties_1ga6af40dabb609ba89f9a173f0c09ff563) - TLV структура.

#### Returns
Код ошибки

#### `public int `[`FNRequestFiscalDocumentTLV`](#group___information_1ga6bb9bb446177afec0269f5835cbcd919)`()` <a name="group___information_1ga6bb9bb446177afec0269f5835cbcd919"></a>

Запросить фискальный документ в формате TLV для дальнейшего чтения при помощи метода [FNReadFiscalDocumentTLV](#group___information_1gaf1ad11df2180d0b4752f72d8fde26f9b).

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД.

Модифицируемые свойства:

* [DocumentType](Properties#group___properties_1gaac0bfa8c1cdea3a5e9d44e58793663f8) - тип фискального документа,

* [DataLength](Properties#group___properties_1ga4c03c2fe55abd4add6e08a32124620ce) - длина данных.

#### Returns
Код ошибки

#### `public int `[`FNRequestRegistrationTLV`](#group___information_1gab820838eacede87b89d89aaf8a8e7eb0)`()` <a name="group___information_1gab820838eacede87b89d89aaf8a8e7eb0"></a>

Запрос параметра открытия ФН.

Позволяет получить отдельные теги из документов регистрации/перерегистрации

Работает только с онлайн-кассами.

* - длина ответного сообщения зависит от TLV структуры, возвращаемой ФН на заданный номер тега (кроме FFFFh);

* - при запросе всех тегов TLV структура не возвращается (X=0).

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [RegistrationNumber](Properties#group___properties_1gad883d00ab08f0c16eabfbb842524a7d6) - порядковый номер отчета о регистрации/перерегистрации

* [TagNumber](Properties#group___properties_1gabe8221e301f5a8f0a240ba10de05ed5f) - Номер тега (Тип Т, TLV параметра)

#### Returns
Код ошибки

#### `public int `[`FNResetState`](#group___information_1ga9c06d66c76791e9e89b4a82f650ab110)`()` <a name="group___information_1ga9c06d66c76791e9e89b4a82f650ab110"></a>

Сбросить состояние ФН.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [RequestType](Properties#group___properties_1ga4f02124cd8c40b0f3b37bb0b79977941) - тип запроса,

#### Returns
Код ошибки

#### `public int `[`GetCashReg`](#group___information_1ga8d3f7652dddf0ee78840f3ac8a315a1b)`()` <a name="group___information_1ga8d3f7652dddf0ee78840f3ac8a315a1b"></a>

Получить денежный регистр.

Запрос содержимого денежного регистра (см. «Инструкцию по эксплуатации»/«Руководство оператора», раздел «О денежных и операционных регистрах»).

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [RegisterNumber](Properties#group___properties_1gabcb5e2218cd292d08e684f5176279161) - номер денежного регистра(0 - 255).

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [ContentsOfCashRegister](Properties#group___properties_1ga4bf37ba40391ce0f28b91e1f7cc98e2b) - содержимое денежного регистра,

* [NameCashReg](Properties#group___properties_1gaea5e9e703d3bf84f9471879ceb880ef0) - наименование денежного регистра.

#### Returns
Код ошибки

#### `public int `[`GetCashRegEx`](#group___information_1gaeaf42b2f03c221c2d88e82f372ed4ad1)`()` <a name="group___information_1gaeaf42b2f03c221c2d88e82f372ed4ad1"></a>

Получить денежный регистр доп.

Запрос содержимого денежного регистра (см. «Инструкцию по эксплуатации»/«Руководство оператора», раздел «О денежных и операционных регистрах»).

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [RegisterNumber](Properties#group___properties_1gabcb5e2218cd292d08e684f5176279161) - номер денежного регистра(0 - 65535).

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [ContentsOfCashRegister](Properties#group___properties_1ga4bf37ba40391ce0f28b91e1f7cc98e2b) - содержимое денежного регистра,

* [NameCashRegEx](Properties#group___properties_1ga6a65974f3f3bdaf8033e2910168dca09) - наименование денежного регистра.

#### Returns
Код ошибки

#### `public int `[`GetOperationReg`](#group___information_1gaf50a485a82d2866f0f9ff3427b1d8d54)`()` <a name="group___information_1gaf50a485a82d2866f0f9ff3427b1d8d54"></a>

Получить операционный регистр.

Запрос содержимого операционного регистра.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [RegisterNumber](Properties#group___properties_1gabcb5e2218cd292d08e684f5176279161) - номер операционного регистра(0 - 65535).

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [ContentsOfOperationRegister](Properties#group___properties_1ga170b83665f39454e55b293a67dd286bf) - содержимое операционного регистра,

* [NameOperationReg](Properties#group___properties_1gaf64f749f1820789668fb70294a9236d2) - имя операционного регистра.

#### Returns
Код ошибки

#### `public int `[`PrintOperationReg`](#group___information_1ga58949da39869aeaf78fcfe1b8ac060a5)`()` <a name="group___information_1ga58949da39869aeaf78fcfe1b8ac060a5"></a>

Печать операционных регистров.

Метод печатает содержимое операционных регистров.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль администратора или системного администратора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки


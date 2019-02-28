## Методы для открытия/закрытия смены, отчеты ФР и ФН

### Открыть/закрыть смену, отчеты ФР
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`FNBeginOpenSession`](#group___reports_1gacde488123f6650b7ea651bb938fcad08)`()`            | Начать открытие смены.
`public int `[`FNBeginCloseSession`](#group___reports_1ga1106b3effbb84252ce1886ef2ee96db1)`()`            | Начать закрытие смены.
`public int `[`FNCloseSession`](#group___reports_1gaf138744ecd03bb056156194f2acaf9c5)`()`            | Закрыть смену.
`public int `[`FNOpenSession`](#group___reports_1ga1ace1270f87bd2364e6727901daea519)`()`            | Открыть смену ФН.
`public int `[`OpenSession`](#group___reports_1ga5131b3e335c894a1cfbc6e43e25467b4)`()`            | Открыть смену.
`public int `[`PrintCashierReport`](#group___reports_1ga83e2d07d835321b52d293518de414488)`()`            | Снять отчет по кассирам.
`public int `[`PrintDepartmentReport`](#group___reports_1ga8115ee07f37048ef17338a9167282c93)`()`            | Напечатать отчет по отделам.
`public int `[`PrintReportWithCleaning`](#group___reports_1gaff1205a0c87d915ef16fc71eb517e8cb)`()`            | Снять отчёт с гашением.
`public int `[`PrintReportWithoutCleaning`](#group___reports_1gaa306f96fa4aa2de814c0aac58e30a951)`()`            | Снять отчёт без гашения.
`public int `[`PrintZReportFromBuffer`](#group___reports_1ga2b37b6ccff29588715bd97c1d11f034f)`()`            | Распечатать отчет из буфера.
`public int `[`PrintZReportInBuffer`](#group___reports_1gaec8d55822c6fd7f2d1e358660da21d5e)`()`            | Суточный отчет с гашением в буфер.
`public int `[`PrintTaxReport`](#group___reports_1ga6d17d69da06ad188a9a9b66bac42c32d)`()`            | Напечатать отчет по налогам

### Отчеты ФН
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`FNBeginCalculationStateReport`](#group___reports_1gaccba72b54142fe1e966442e3edbed591)`()`            | Начать формирование отчета о состоянии расчетов.
`public int `[`FNBeginRegistrationReport`](#group___reports_1gaf0dcdcbccb949e6435e77c4684d9e4b4)`()`            | Начать формирование отчета о регистрации ККТ.
`public int `[`FNBuildCalculationStateReport`](#group___reports_1gaa3146b4324fe3ec4a86631838896e234)`()`            | Сформировать отчет о состоянии расчетов.
`public int `[`FNBuildRegistrationReport`](#group___reports_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2)`()`            | Сформировать отчет о регистрации ФН.
`public int `[`FNBuildReregistrationReport`](#group___reports_1ga7a7bcd34b156c9fa1cf785b7cf1a4f02)`()`            | Сформировать отчет о перерегистрации ФН.

## Members

#### `public int `[`FNBeginCalculationStateReport`](#group___reports_1gaccba72b54142fe1e966442e3edbed591)`()` <a name="group___reports_1gaccba72b54142fe1e966442e3edbed591"></a>

Начать формирование отчета о состоянии расчетов.

После вызова данного метода возможна отправка дополнительных TLV-Тегов (согласно документу ФНС «Форматы фискальных документов») при помощи метода [FNSendTLV](Methods_Receipt#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371). Далее для проведения отчета необходимо вызвать метод [FNBuildCalculationStateReport](#group___reports_1gaa3146b4324fe3ec4a86631838896e234)

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

#### Returns
Код ошибки
#### `public int `[`FNBeginCloseSession`](#group___reports_1ga1106b3effbb84252ce1886ef2ee96db1)`()` <a name="group___reports_1ga1106b3effbb84252ce1886ef2ee96db1"></a>

Начать закрытие смены.

После вызова данного метода возможна отправка дополнительных TLV-Тегов (согласно документу ФНС «Форматы фискальных документов») при помощи метода [FNSendTLV](Methods_Receipt#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371). Далее для завершения закрытия смены необходимо вызвать метод [FNCloseSession](#group___reports_1gaf138744ecd03bb056156194f2acaf9c5)

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

#### Returns
Код ошибки

**See also**: [FNCloseSession](#group___reports_1gaf138744ecd03bb056156194f2acaf9c5), [FNSendTLV](#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371)

#### `public int `[`FNBeginOpenSession`](#group___reports_1gacde488123f6650b7ea651bb938fcad08)`()` <a name="group___reports_1gacde488123f6650b7ea651bb938fcad08"></a>

Начать открытие смены.

После вызова данного метода возможна отправка дополнительных TLV-Тегов (согласно документу ФНС «Форматы фискальных документов») при помощи метода [FNSendTLV](Methods_Receipt#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371). Далее необходимо вызвать метод [FNOpenSession](#group___reports_1ga1ace1270f87bd2364e6727901daea519).

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

#### Returns
Код ошибки

**See also**: [FNBeginOpenSession](#group___reports_1gacde488123f6650b7ea651bb938fcad08), [FNSendTLV](Methods_Receipt#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371)

#### `public int `[`FNBeginRegistrationReport`](#group___reports_1gaf0dcdcbccb949e6435e77c4684d9e4b4)`()` <a name="group___reports_1gaf0dcdcbccb949e6435e77c4684d9e4b4"></a>

Начать формирование отчета о регистрации ККТ.

После вызова данного метода возможна отправка дополнительных TLV-Тегов (согласно документу ФНС «Форматы фискальных документов») при помощи метода [FNSendTLV](Methods_Receipt#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371). Далее для проведения отчета необходимо вызвать метод [FNBuildRegistrationReport](#group___reports_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2).

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [ReportTypeInt](Properties#group___properties_1gafa398ecf9159c774cc9d6bac7589d1c7) - тип отчета.

#### Returns
Код ошибки

#### `public int `[`FNBuildCalculationStateReport`](#group___reports_1gaa3146b4324fe3ec4a86631838896e234)`()` <a name="group___reports_1gaa3146b4324fe3ec4a86631838896e234"></a>

Сформировать отчет о состоянии расчетов.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

Модифицируемые свойства:

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД,

* [FiscalSign](Properties#group___properties_1ga13904644ef4bed7bb13650de7e453896) - фискальный признак,

* [FiscalSignAsString](Properties#group___properties_1ga26eabd86b4ca8d1d04fb94731d661803) - фискальный признак документа в виде строки,

* [DocumentCount](Properties#group___properties_1gaf0473f99633d93f45b98a0ea09440ac5) - количество неподтвержденных документов,

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - дата первого неподтверждённого документа.

#### Returns
Код ошибки

#### `public int `[`FNBuildRegistrationReport`](#group___reports_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2)`()` <a name="group___reports_1ga4c9c962a4a14b89e7e7fd88ab1ec0ba2"></a>

Сформировать отчет о регистрации ФН.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [INN](Properties#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) - ИНН,

* [KKTRegistrationNumber](Properties#group___properties_1ga222bf2fe1ebe04dd720ef0d67671d285) - регистрационный номер ККТ,

* [TaxType](Properties#group___properties_1ga9d77bd41c785a8738cb015c4824b342f) - код системы налогообложения,

* [WorkMode](Properties#group___properties_1ga74ca576dec504e454333aacb1bd40f1f) - режим работы.

Модифицируемые свойства:

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД,

* [FiscalSign](Properties#group___properties_1ga13904644ef4bed7bb13650de7e453896) - фискальный признак,

* [FiscalSignAsString](Properties#group___properties_1ga26eabd86b4ca8d1d04fb94731d661803) - фискальный признак документа в виде строки.

#### Returns
Код ошибки

#### `public int `[`FNBuildReregistrationReport`](#group___reports_1ga7a7bcd34b156c9fa1cf785b7cf1a4f02)`()` <a name="group___reports_1ga7a7bcd34b156c9fa1cf785b7cf1a4f02"></a>

Сформировать отчет о перерегистрации ФН.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [INN](Properties#group___properties_1ga6b484429951e9fc28bd16b9cd87776ab) - ИНН,

* [KKTRegistrationNumber](Properties#group___properties_1ga222bf2fe1ebe04dd720ef0d67671d285) - регистрационный номер ККТ,

* [TaxType](Properties#group___properties_1ga9d77bd41c785a8738cb015c4824b342f) - код системы налогообложения,

* [WorkMode](Properties#group___properties_1ga74ca576dec504e454333aacb1bd40f1f) - режим работы,

* [RegistrationReasonCode](Properties#group___properties_1ga01f90fa001f9c26aaa176822b79e13a1) - код причины перерегистрации.

Модифицируемые свойства:

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД,

* [FiscalSign](Properties#group___properties_1ga13904644ef4bed7bb13650de7e453896) - фискальный признак,

* [FiscalSignAsString](Properties#group___properties_1ga26eabd86b4ca8d1d04fb94731d661803) - фискальный признак документа в виде строки.

#### Returns
Код ошибки

#### `public int `[`FNCloseSession`](#group___reports_1gaf138744ecd03bb056156194f2acaf9c5)`()` <a name="group___reports_1gaf138744ecd03bb056156194f2acaf9c5"></a>

Закрыть смену.

Метод закрывает смену и печатает сменный отчет с гашением.

Предварительно можно вызвать [FNBeginCloseSession](#group___reports_1ga1106b3effbb84252ce1886ef2ee96db1) и передать дополнительные TLV-Теги при помощи метода [FNSendTLV](Methods_Receipt#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371).

Работает в режимах 2 и 3. Переводит ККМ в режим 4.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

**See also**: [FNBeginCloseSession](#group___reports_1ga1106b3effbb84252ce1886ef2ee96db1), [FNSendTLV](Methods_Receipt#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371)

#### `public int `[`FNOpenSession`](#group___reports_1ga1ace1270f87bd2364e6727901daea519)`()` <a name="group___reports_1ga1ace1270f87bd2364e6727901daea519"></a>

Открыть смену ФН.

Если при открытии смены необходимо передать дополнительные теги, то можно предварительно вызвать [FNBeginOpenSession](#group___reports_1gacde488123f6650b7ea651bb938fcad08), передать теги с помощью [FNSendTLV](#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371) и в заключение вызвать [FNOpenSession](#group___reports_1ga1ace1270f87bd2364e6727901daea519).

Работает в режиме 4. Переводит ККМ в режим 2.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

#### Returns
Код ошибки

**See also**: [FNBeginOpenSession](#group___reports_1gacde488123f6650b7ea651bb938fcad08), [FNSendTLV](#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371)

#### `public int `[`OpenSession`](#group___reports_1ga5131b3e335c894a1cfbc6e43e25467b4)`()` <a name="group___reports_1ga5131b3e335c894a1cfbc6e43e25467b4"></a>

Открыть смену.

Работает в режиме 4. Переводит ККМ в режим 2.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

#### Returns
Код ошибки

> Deprecated: Для онлайн-касс лучше использовать метод [FNOpenSession](#group___reports_1ga1ace1270f87bd2364e6727901daea519).

#### `public int `[`PrintCashierReport`](#group___reports_1ga83e2d07d835321b52d293518de414488)`()` <a name="group___reports_1ga83e2d07d835321b52d293518de414488"></a>

Снять отчет по кассирам.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

#### Returns
Код ошибки

#### `public int `[`PrintDepartmentReport`](#group___reports_1ga8115ee07f37048ef17338a9167282c93)`()` <a name="group___reports_1ga8115ee07f37048ef17338a9167282c93"></a>

Напечатать отчет по отделам.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`PrintReportWithCleaning`](#group___reports_1gaff1205a0c87d915ef16fc71eb517e8cb)`()` <a name="group___reports_1gaff1205a0c87d915ef16fc71eb517e8cb"></a>

Снять отчёт с гашением.

Метод печатает сменный отчет с гашением.

Работает в режимах 2 и 3. Переводит ККМ в режим 4.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

> Deprecated: Для онлайн-касс лучше использовать метод [FNCloseSession](#group___reports_1gaf138744ecd03bb056156194f2acaf9c5).

#### `public int `[`PrintReportWithoutCleaning`](#group___reports_1gaa306f96fa4aa2de814c0aac58e30a951)`()` <a name="group___reports_1gaa306f96fa4aa2de814c0aac58e30a951"></a>

Снять отчёт без гашения.

Метод печатает сменный отчет без гашения.

Работает в режимах 2, 3 и 4. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`PrintTaxReport`](#group___reports_1ga6d17d69da06ad188a9a9b66bac42c32d)`()` {#group___reports_1ga6d17d69da06ad188a9a9b66bac42c32d}

Напечатать отчет по налогам

Используемые свойства:

* [Password](#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`PrintZReportFromBuffer`](#group___reports_1ga2b37b6ccff29588715bd97c1d11f034f)`()` <a name="group___reports_1ga2b37b6ccff29588715bd97c1d11f034f"></a>

Распечатать отчёт с гашением из буфера.

Метод печатает предварительно сохраненный в буфер методом [PrintZReportInBuffer](#group___reports_1gaec8d55822c6fd7f2d1e358660da21d5e) отчет с гашением. Если в буфере нет сохраненного отчета, выдается ошибка(209) "Нет данных в буфере".

Не меняет режима ККМ. При печати ККТ переходит в режим 0.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`PrintZReportInBuffer`](#group___reports_1gaec8d55822c6fd7f2d1e358660da21d5e)`()` <a name="group___reports_1gaec8d55822c6fd7f2d1e358660da21d5e"></a>

Снять отчёт с гашением в буфер.

Метод выполняет отчет с гашением и сохраняет его в буфер. Если внутренний буфер ККТ заполнен, выдается ошибка 75 (4Bh), “Буфер чека переполнен” Распечатать отчет из буфера можно методом 
**See also**: [PrintZReportFromBuffer](#group___reports_1ga2b37b6ccff29588715bd97c1d11f034f)

Работает в режимах 2 и 3. Переводит ККМ в режим 4.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки


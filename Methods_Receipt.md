## Методы формирования чека

### Операции в чеке

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`CancelCheck`](#group___receipt_1gaae87ee5687c54e26fde7a2ba1dc8525f)`()`            | Аннулировать чек.
`public int `[`CashIncome`](#group___receipt_1gaba64200fc90b64fb648e68cb896b16d8)`()`            | Внесение.
`public int `[`CashOutcome`](#group___receipt_1gac7642930fa3edd9c110de355233631ef)`()`            | Выплата.
`public int `[`CheckSubTotal`](#group___receipt_1gaee657032d8b50bb313fb5b00d8b2b86f)`()`            | Подытог чека.
`public int `[`ContinuePrint`](#group___receipt_1ga4f5c4739a9a187ae7b2c2be0f56596a1)`()`            | Продолжить печать.
`public int `[`CutCheck`](#group___receipt_1ga0a1172b1480c461dd17352c7b425c0ac)`()`            | Отрезать чек.
`public int `[`FeedDocument`](#group___receipt_1ga5c6d2905f7949dbaf8013beb99fc19d4)`()`            | Продвинуть документ.
`public int `[`FNCancelDocument`](#group___receipt_1gad44d678ceae6b7a39f4dcddec2ee3683)`()`            | Отменить документ ФН.
`public int `[`FNCloseCheckEx`](#group___receipt_1ga8f0dab763204209edd8f164f9ef5493b)`()`            | Закрытие чека расширенное в ФН
`public int `[`FNOperation`](#group___receipt_1ga213cfe07a2309cb0bfc00ca58f984ab4)`()`            | Операция в ФН.
`public int `[`FNStorno`](#group___receipt_1gac34314c231c4acdf3483b35814987be3)`()`            | Сторно ФН
`public int `[`OpenCheck`](#group___receipt_1ga9e42bf3304c2d0851258c305b8a6d817)`()`            | Открыть чек.
`public int `[`SysAdminCancelCheck`](#group___receipt_1ga2a018a7ab6cb289b1af74fb2048a6e76)`()`            | Отмена чека администратором.

### Методы работы с тэгами
 Members&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`FNAddTag`](#group___receipt_1ga6cd9c7ec9a5216b1bf9bec08fa084752)`()`            | Добавить тег.
`public int `[`FNBeginSTLVTag`](#group___receipt_1ga82f011841669c7750f3a478904fabc35)`()`            | Начать СТЛВ тег.
`public int `[`FNSendCustomerEmail`](#group___receipt_1ga6cd8be0e618bb820b857d4b599643787)`()`            | Передает в ФН тег 1008(“телефон или e-mail покупателя”)
`public int `[`FNSendItemCodeData`](#group___receipt_1gaa0b0af65c7a40a4d26e398a501e07b18)`()`            | Отправить КТН тег
`public int `[`FNSendSenderEmail`](#group___receipt_1ga4811f6543294e64cbe66aaef1c3a1b66)`()`            | Передает в ФН тег 1117(“адрес электронной почты отправителя чека”)
`public int `[`FNSendSTLVTag`](#group___receipt_1gae8d1b91626f7e426c133af6f8201addb)`()`            | Отправить СТЛВ тег.
`public int `[`FNSendSTLVTagOperation`](#group___receipt_1ga4ff3471a603ce6e63a261af55c312289)`()`            | Отправить СТЛВ тег, привязанный к операции.
`public int `[`FNSendTag`](#group___receipt_1ga9e5c46c7c8a5d615bc18b2999180c050)`()`            | Отправить произвольный тег в ФН
`public int `[`FNSendTagOperation`](#group___receipt_1gadc3db9c80b01f987707491e3d3a05cf5)`()`            | Отправить тег, привязанный к операции.
`public int `[`FNSendTLV`](#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371)`()`            | Передать структуру TLV в ФН.
`public int `[`FNSendTLVOperation`](#group___receipt_1gab886c26fbb73ec0e2f2bd52f721e9f51)`()`            | Отправить TLV, привязанный к операции.

### Чек коррекции
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`FNBeginCorrectionReceipt`](#group___receipt_1ga328d7f37ec5e9f659a406b7722089917)`()`            | Начать формирование чека коррекции.
`public int `[`FNBuildCorrectionReceipt`](#group___receipt_1ga83d6f56e4721143936f519bdd66e900c)`()`            | Сформировать чек коррекции ФН.
`public int `[`FNBuildCorrectionReceipt2`](#group___receipt_1gaee9e3360c562ab9b43163bc42e9a61bf)`()`            | Сформировать чек коррекции V2.

## Members

#### `public int `[`CancelCheck`](#group___receipt_1gaae87ee5687c54e26fde7a2ba1dc8525f)`()` <a name="group___receipt_1gaae87ee5687c54e26fde7a2ba1dc8525f"></a>

Аннулировать чек.

Операция производит аннулирование (отмену) всего чека.

8. Переводит ККМ в режим, в котором ККМ была до открытия чека, или в режим 3.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`CashIncome`](#group___receipt_1gaba64200fc90b64fb648e68cb896b16d8)`()` <a name="group___receipt_1gaba64200fc90b64fb648e68cb896b16d8"></a>

Внесение.

Метод регистрирует внесение денежной суммы в кассу.

Работает в режимах 2, 3, 4, 7 и 9. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - вносимая сумма.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован

* [OpenDocumentNumber](Properties#group___properties_1ga082b090db914cc21878bc6b4fa5f429a) - cквозной номер последнего документа ККМ

#### Returns
Код ошибки

#### `public int `[`CashOutcome`](#group___receipt_1gac7642930fa3edd9c110de355233631ef)`()` <a name="group___receipt_1gac7642930fa3edd9c110de355233631ef"></a>

Выплата.

Метод регистрирует выплату денежной суммы из кассы.

Работает в режимах 2, 3, 4, 7 и 9. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - вносимая сумма.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован

* [OpenDocumentNumber](Properties#group___properties_1ga082b090db914cc21878bc6b4fa5f429a) - cквозной номер последнего документа ККМ.

#### Returns
Код ошибки

#### `public int `[`CheckSubTotal`](#group___receipt_1gaee657032d8b50bb313fb5b00d8b2b86f)`()` <a name="group___receipt_1gaee657032d8b50bb313fb5b00d8b2b86f"></a>

Подытог чека.

Метод возвращает подытог текущего чека.

8. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - подытог текущего чека. 

#### Returns
Код ошибки

#### `public int `[`ContinuePrint`](#group___receipt_1ga4f5c4739a9a187ae7b2c2be0f56596a1)`()` <a name="group___receipt_1ga4f5c4739a9a187ae7b2c2be0f56596a1"></a>

Продолжить печать.

Команда возобновления печати после заправки в ККМ бумаги. После заправки бумаги ККМ находится в подрежиме 3 (см. свойство ECRAdvancedMode) до тех пор, пока не будет вызван данный метод.

Работает в любом режиме, но только в подрежиме 3. Не меняет режима ККМ, но выводит из подрежима 3.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

#### Returns
Код ошибки

#### `public int `[`CutCheck`](#group___receipt_1ga0a1172b1480c461dd17352c7b425c0ac)`()` <a name="group___receipt_1ga0a1172b1480c461dd17352c7b425c0ac"></a>

Отрезать чек.

Метод подает на принтер чеков команду «Отрезать чек». Перед исполнением метода необходимо задать способ отрезки («Полная» или «Неполная») в свойстве CutType. После отрезки в зависимости от значения свойства FeedAfterCut может производиться автоматическая промотка чековой ленты. Количество строк промотки необходимо задать в свойстве FeedLineCount.

Метод может вызываться в любом режиме, кроме 8, 10, 11, 12, 14 и подрежимов 4 и 5. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [CutType](Properties#group___properties_1ga9e0468f9acab4e8b26833c1fdf1e856c) - тип отрезки(TRUE – неполная отрезка, FALSE – полная отрезка)

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

#### Returns
Код ошибки

#### `public int `[`FeedDocument`](#group___receipt_1ga5c6d2905f7949dbaf8013beb99fc19d4)`()` <a name="group___receipt_1ga5c6d2905f7949dbaf8013beb99fc19d4"></a>

Продвинуть документ.

Продвигает документ на указанное в свойстве StringQuantity количество строк. Продвигаемый документ задается свойствами UseSlipDocument, UseReceiptRibbon, UseJournalRibbon.

Метод может вызываться в любом режиме, кроме режимов 8, 10, 11, 12, 14 и подрежимов 4 и 5. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [StringQuantity](Properties#group___properties_1ga1e085fa78324a8a1f3641c3dc268ea06) - количество строк, на которое необходимо продвинуть документ,

* [UseSlipDocument](Properties#group___properties_1gaaf34291bc156ce429d52a6d11c4a39d3) - продвинуть подкладной документ,

* [UseReceiptRibbon](Properties#group___properties_1ga68f90c0a96ac48b90b078d1a02bb47b9) - продвинуть чековую ленту,

* [UseJournalRibbon](Properties#group___properties_1ga388b9d3758d551e62bf07a981ae564ab) - продвинуть ленту операционного журнала.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`FNAddTag`](#group___receipt_1ga6cd9c7ec9a5216b1bf9bec08fa084752)`()` <a name="group___receipt_1ga6cd9c7ec9a5216b1bf9bec08fa084752"></a>

Добавить тег.

Добавляет тег (не STLV) к родительскому STLV-тегу с указанным TagID. Может быть вызван только после вызова [FNBeginSTLVTag](#group___receipt_1ga82f011841669c7750f3a478904fabc35).

Работает только с онлайн-кассами.

Используемые свойства:

* [TagID](Properties#group___properties_1ga279fcccff50e14570aa7c10f8ec3d831) - ID родительского STLV-тега,

* [TagNumber](Properties#group___properties_1gabe8221e301f5a8f0a240ba10de05ed5f) - номерТега STLV,

* [TagType](Properties#group___properties_1ga9d13eb74d5ea42cb2e3a14a7f2ee1822) - тип тега,

* [TagValueInt](Properties#group___properties_1ga2225c0cc66cd59ff7ae4e3311c98deff) - значение целочисленного тега,

* [TagValueStr](Properties#group___properties_1gad7a895238bbb2dc60630f7f1107f9ce2) - строковое значение тега,

* [TagValueFVLN](Properties#group___properties_1gaec5ab07f394d955b02af1409214e2e66) - значение тега с плавающей запятой,

* [TagValueDateTime](Properties#group___properties_1ga85f591e34184b62d10463f943706c40a) - значение тега с датой и временем,

* [TagValueBin](Properties#group___properties_1gaad248f6356391a221b66b26ab437540e) Строка - значение тега с бинарными данными,

* [TagValueLength](Properties#group___properties_1gab98ffdfbf5de1d6531ef117740378f21) - количество байт длины значения тега.

#### Returns
Код ошибки

**See also**: [FNBeginSTLVTag](#group___receipt_1ga82f011841669c7750f3a478904fabc35)

#### `public int `[`FNBeginCorrectionReceipt`](#group___receipt_1ga328d7f37ec5e9f659a406b7722089917)`()` <a name="group___receipt_1ga328d7f37ec5e9f659a406b7722089917"></a>

Начать формирование чека коррекции.

После вызова данного метода возможна отправка дополнительных TLV-Тегов (согласно документу ФНС «Форматы фискальных документов») при помощи метода [FNSendTLV](#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371). Далее для проведения отчета необходимо вызвать метод [FNBuildCorrectionReceipt](#group___receipt_1ga83d6f56e4721143936f519bdd66e900c).

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

#### Returns
Код ошибки

#### `public int `[`FNBeginSTLVTag`](#group___receipt_1ga82f011841669c7750f3a478904fabc35)`()` <a name="group___receipt_1ga82f011841669c7750f3a478904fabc35"></a>

Начать СТЛВ тег.

Начинает формирование тега STLV(тег, включающий в себя другие вложенные теги).

Для добавления обычных(не STLV) вложенных тегов после вызова [FNBeginSTLVTag](#group___receipt_1ga82f011841669c7750f3a478904fabc35) необходимо использовать метод [FNAddTag](#group___receipt_1ga6cd9c7ec9a5216b1bf9bec08fa084752). Для того, чтобы добавить внутрь STLV-тега еще один STLV-тег, нужно повторно вызвать [FNBeginSTLVTag](#group___receipt_1ga82f011841669c7750f3a478904fabc35). Метод модифицирует свойство TagID для идентификации STLV-тега, в который будут добавляться следующие теги. При первом вызове [FNBeginSTLVTag](#group___receipt_1ga82f011841669c7750f3a478904fabc35) вернет TagID = 0.

К примеру, следующая последовательность вызовов : FNBeginSTLVTag FNAddTag FNAddTag FNBeginSTLVTag FNAddTag FNAddTag cоздаст следующую STLV-структуру: STLV Tag 1 Tag 2 STLV Tag 1 Tag 2

Для отправки сформированного STLV-тега следует использовать метод [FNSendSTLVTag](#group___receipt_1gae8d1b91626f7e426c133af6f8201addb) либо [FNSendSTLVTagOperation](#group___receipt_1ga4ff3471a603ce6e63a261af55c312289). После вызова одного из этих методов STLV-структура очищается и снова можно начать формирование следующей STLV- структуры методом [FNBeginSTLVTag](#group___receipt_1ga82f011841669c7750f3a478904fabc35).

Работает только с онлайн-кассами.

Используемые свойства:

* [TagID](Properties#group___properties_1ga279fcccff50e14570aa7c10f8ec3d831) - ID родительского STLV-тега(необязателен при первом вызове [FNSendSTLVTag](#group___receipt_1gae8d1b91626f7e426c133af6f8201addb)),

* [TagNumber](Properties#group___properties_1gabe8221e301f5a8f0a240ba10de05ed5f) - номерТега STLV,

Модифицируемые свойства:

* [TagID](Properties#group___properties_1ga279fcccff50e14570aa7c10f8ec3d831) - ID созданного STLV-тега.

#### Returns
Код ошибки

**See also**: [FNAddTag](#group___receipt_1ga6cd9c7ec9a5216b1bf9bec08fa084752)

#### `public int `[`FNBuildCorrectionReceipt`](#group___receipt_1ga83d6f56e4721143936f519bdd66e900c)`()` <a name="group___receipt_1ga83d6f56e4721143936f519bdd66e900c"></a>

Сформировать чек коррекции ФН.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - итог чека,

* [CheckType](Properties#group___properties_1ga8c8729c0e051e112febacd4f7f9ee91d) - тип чека.

Модифицируемые свойства:

* [ReceiptNumber](Properties#group___properties_1ga92a06def2b034c92049049ace2a89f45) - номер чека,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД,

* [FiscalSign](Properties#group___properties_1ga13904644ef4bed7bb13650de7e453896) - фискальный признак,

* [FiscalSignAsString](Properties#group___properties_1ga26eabd86b4ca8d1d04fb94731d661803) - фискальный признак документа в виде строки.

#### Returns
Код ошибки

> Deprecated:

#### `public int `[`FNBuildCorrectionReceipt2`](#group___receipt_1gaee9e3360c562ab9b43163bc42e9a61bf)`()` <a name="group___receipt_1gaee9e3360c562ab9b43163bc42e9a61bf"></a>

Сформировать чек коррекции V2.

Сформировать чек коррекции. Команда версии 2. См. так же [FNBeginCorrectionReceipt](#group___receipt_1ga328d7f37ec5e9f659a406b7722089917).

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [CorrectionType](Properties#group___properties_1gad1b31d0c95b9d0b5d0d3a95b926f3ced) - Тип коррекции

* [CalculationSign](Properties#group___properties_1gade588e032ba5ae65c0cb21420f129eb6) - Признак расчёта

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - cумма по чеку,

* [Summ2](Properties#group___properties_1gae72561e31be15f48c238c6d405237446) - cумма по чеку наличными,

* [Summ3](Properties#group___properties_1ga6aa74e872033dd4becbfb8a7eb10fec8) - сумма по чеку электронными,

* [Summ4](Properties#group___properties_1ga1427c65b8ab695dc9acfe81b6ad29a7c) - сумма по чеку предоплатой,

* [Summ5](Properties#group___properties_1gaaa413f918ef3ce78926c42b4849aaae5) - сумма по чеку постоплатой,

* [Summ6](Properties#group___properties_1gacadcc50af0653404274b90cd6aa16f1c) - сумма по чеку встречным представлением,

* [Summ7](Properties#group___properties_1gabcf5ffaf4ad76016ce20f3e73c361796) - сумма НДС 18%,

* [Summ8](Properties#group___properties_1gad0454ca0bbf08b3afd37d2eb0570b254) - сумма НДС 10%,

* [Summ9](Properties#group___properties_1gaa25f0adf4dd0ef8493899cfdefaede2d) - сумма расчета по ставке 0%,

* [Summ10](Properties#group___properties_1gac32b675993b12f9f363654ed6f883dc0) - сумма расчета по чеку без НДС,

* [Summ11](Properties#group___properties_1ga7fd22c7997758962c197d46de61eeffe) - сумма расчета по чеку 18/118,

* [Summ12](Properties#group___properties_1ga938dad2c1564af35e514989dc4296625) - сумма расчета по расч. ставке 10/110,

* [TaxType](Properties#group___properties_1ga9d77bd41c785a8738cb015c4824b342f) - код применяемой системы налогооблажения.

Модифицируемые свойства:

* [ReceiptNumber](Properties#group___properties_1ga92a06def2b034c92049049ace2a89f45) - номер чека,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер фискального документа,

* [FiscalSign](Properties#group___properties_1ga13904644ef4bed7bb13650de7e453896) - фискальный признак.

#### Returns
Код ошибки

#### `public int `[`FNCancelDocument`](#group___receipt_1gad44d678ceae6b7a39f4dcddec2ee3683)`()` <a name="group___receipt_1gad44d678ceae6b7a39f4dcddec2ee3683"></a>

Отменить документ ФН.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль администратора.

#### Returns
Код ошибки

#### `public int `[`FNCloseCheckEx`](#group___receipt_1ga8f0dab763204209edd8f164f9ef5493b)`()` <a name="group___receipt_1ga8f0dab763204209edd8f164f9ef5493b"></a>

Закрытие чека расширенное в ФН

Закрытие чека расширенное в ФН.

Работает только с онлайн-кассами.

Согласно ФФД 1.05 для указания суммы предварительной оплаты (аванс) необходимо использовать свойство [Summ14](Properties#group___properties_1ga5bccaa379c46bbb5a49b0ff18167156d), для суммы последующей оплаты (кредит) необходимо использовать свойство [Summ15](Properties#group___properties_1ga1d5b05fefc64523cc5de518e30703951), для иной формы оплаты(оплата встречным предоставлением) необходимо использовать свойство [Summ16](Properties#group___properties_1gab578653a3da1248e92b5c4a1e572446c).

В режиме начисления налогов 1(1 - я таблица) суммы налогов на позицию и на чек должны передаваться из верхнего ПО.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - сумма типа оплаты 1,

* [Summ2](Properties#group___properties_1gae72561e31be15f48c238c6d405237446) - сумма типа оплаты 2,

* [Summ3](Properties#group___properties_1ga6aa74e872033dd4becbfb8a7eb10fec8) - сумма типа оплаты 3,

* [Summ4](Properties#group___properties_1ga1427c65b8ab695dc9acfe81b6ad29a7c) - сумма типа оплаты 4,

* [Summ5](Properties#group___properties_1gaaa413f918ef3ce78926c42b4849aaae5) - сумма типа оплаты 5,

* [Summ6](Properties#group___properties_1gacadcc50af0653404274b90cd6aa16f1c) - сумма типа оплаты 6,

* [Summ7](Properties#group___properties_1gabcf5ffaf4ad76016ce20f3e73c361796) - сумма типа оплаты 7,

* [Summ8](Properties#group___properties_1gad0454ca0bbf08b3afd37d2eb0570b254) - сумма типа оплаты 8,

* [Summ9](Properties#group___properties_1gaa25f0adf4dd0ef8493899cfdefaede2d) - сумма типа оплаты 9,

* [Summ10](Properties#group___properties_1gac32b675993b12f9f363654ed6f883dc0) - сумма типа оплаты 10,

* [Summ11](Properties#group___properties_1ga7fd22c7997758962c197d46de61eeffe) - сумма типа оплаты 11,

* [Summ12](Properties#group___properties_1ga938dad2c1564af35e514989dc4296625) - сумма типа оплаты 12,

* [Summ13](Properties#group___properties_1ga61a458c2448665929f94045992b4f7fe) - сумма типа оплаты 13,

* [Summ14](Properties#group___properties_1ga5bccaa379c46bbb5a49b0ff18167156d) - сумма предварительной оплаты (аванс),

* [Summ15](Properties#group___properties_1ga1d5b05fefc64523cc5de518e30703951) - сумма последующей оплаты (кредит),

* [Summ16](Properties#group___properties_1gab578653a3da1248e92b5c4a1e572446c) - сумма иной формы оплаты (оплата встречным предоставлением),

* [RoundingSumm](Properties#group___properties_1gad369aa0091126bbf115d648b10faadf3) - округление до рубля в копейках,

* [TaxValue1](Properties#group___properties_1gaab81feb3f7dad4d277ae24ba9858caa9) - сумма налога 1,

* [TaxValue2](Properties#group___properties_1ga2338801f6d30e903009b377c7ff15e38) - сумма налога 2,

* [TaxValue3](Properties#group___properties_1ga91a8e70fcf9f598a3ad6608f6119bc00) - сумма налога 3,

* [TaxValue4](Properties#group___properties_1gaf97f61e092455223ca53ee90bceb9a1f) - сумма налога 4,

* [TaxValue5](Properties#group___properties_1ga4245895b0baa243241ce9dbde46c956f) - сумма налога 5,

* [TaxValue6](Properties#group___properties_1gaab60ad9b855484028103df3b7d05801d) - сумма налога 6,

* [TaxType](Properties#group___properties_1ga9d77bd41c785a8738cb015c4824b342f) - система налогообложения,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) Строка для печати.

Модифицируемые свойства:

* [Change](Properties#group___properties_1ga26a131727825b870ea7565e8c4b7c202) - сумма сдачи,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер ФД,

* [FiscalSign](Properties#group___properties_1ga13904644ef4bed7bb13650de7e453896) - фискальный признак,

* [FiscalSignAsString](Properties#group___properties_1ga26eabd86b4ca8d1d04fb94731d661803) - фискальный признак документа в виде строки.

#### Returns
Код ошибки

#### `public int `[`FNOperation`](#group___receipt_1ga213cfe07a2309cb0bfc00ca58f984ab4)`()` <a name="group___receipt_1ga213cfe07a2309cb0bfc00ca58f984ab4"></a>

Операция в ФН.

Работает только с онлайн-кассами.

Если [Summ1Enabled](Properties#group___properties_1ga7ea720f192e5048458edfc4113c76387) имеет значение "ложь", то сумма операции рассчитывается кассой как цена*количество, в противном случае сумма операции берётся из значения [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) и не должна отличаться более чем на +-1 коп от рассчитанной кассой.

В режиме начисления налогов 1(1 Таблица)налоги на позицию и на чек должны передаваться из верхнего ПО. Если [TaxValueEnabled](Properties#group___properties_1gab43c70068f2161777d97b26b7b586c52) имеет значение "Ложь", то считается, что сумма налога на позицию не указана, в противном случае сумма налога учитывается ФР и передаётся в ОФД. Для налогов 3 и 4 сумма налога всегда считается равной нулю и в ОФД не передаётся.

Если строка начинается символами //, то она передаётся на сервер ОФД, но не печатается на кассе.

Количество округляется до 6 знаков после запятой.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [CheckType](Properties#group___properties_1ga8c8729c0e051e112febacd4f7f9ee91d) - тип операции,

* [Quantity](Properties#group___properties_1gae814bb9f78a2fe4e9add2ddbec374975) - количество (до 6 знаков после запятой),

* [Price](Properties#group___properties_1gac626984dc492a9261fe787c046582a29) - цена(в копейках),

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - сумма операции(в копейках),

* [Summ1Enabled](Properties#group___properties_1ga7ea720f192e5048458edfc4113c76387) - использовать сумму операции,

* [TaxValue](Properties#group___properties_1ga1614328b324a50e74b7601e2255e84af) - сумма нолога(в копейках),

* [TaxValueEnabled](Properties#group___properties_1gab43c70068f2161777d97b26b7b586c52) - использовать сумму налога,

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - налоговая ставка,

* [Department](Properties#group___properties_1ga25e8f3455a02458e60cbd624000c751b) - отдел (0..16 режим свободной продажи, 255 – режим продажи по коду товара),

* [PaymentTypeSign](Properties#group___properties_1gadd0f8ac33dacda1e13622262994e253d) - признак способа расчета,

* [PaymentItemSign](Properties#group___properties_1ga8579b8d1cca2f6015428abb95d1f7ff4) - признак предмета расчета,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - наименование товара.

#### Returns
Код ошибки

#### `public int `[`FNSendCustomerEmail`](#group___receipt_1ga6cd8be0e618bb820b857d4b599643787)`()` <a name="group___receipt_1ga6cd8be0e618bb820b857d4b599643787"></a>

Передает в ФН тег 1008 (“телефон или e-mail покупателя”)

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора

* [CustomerEmail](Properties#group___properties_1gafe45016c6cf01291471bcc9397ac957f)- Еmail покупателя

#### Returns
Код ошибки

#### `public int `[`FNSendItemCodeData`](#group___receipt_1gaa0b0af65c7a40a4d26e398a501e07b18)`()` <a name="group___receipt_1gaa0b0af65c7a40a4d26e398a501e07b18"></a>

Отправить КТН тег

Отправляет тег 1162 (Код товарной номенклатуры), привязанный к операции. Метод должен вызываться только после метода [FNOperation](#group___receipt_1ga213cfe07a2309cb0bfc00ca58f984ab4).

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль пользователя.

* [MarkingType](Properties#group___properties_1gabdf9dd0d02784a4ef4bd89730ba496ab) - Тип маркировки товара. (2 - Изделия из меха, 3 - лекарственные препараты, 5 - Табачные изделия)

* [SerialNumber](Properties#group___properties_1gaa32777d960697ab6c945a6501b1827fe) - для Меха - КиЗ 20 символов; для лекарственных препаратов - Серийный номер 13 символов; для табачных изделий - код идентификации экземпляра, 24 симв.

* [GTIN](Properties#group___properties_1gaf0f531376f02c18deeebf4db9df632a6) - число, преобразуется в 6 байт Big endian

#### Returns
Код ошибки

#### `public int `[`FNSendSenderEmail`](#group___receipt_1ga4811f6543294e64cbe66aaef1c3a1b66)`()` <a name="group___receipt_1ga4811f6543294e64cbe66aaef1c3a1b66"></a>

Передает в ФН тег 1117 (“адрес электронной почты отправителя чека”)

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора

* [EmailAddress](Properties#group___properties_1gaa347e8c6af4cba7c29bc0758c368e9fe)- Еmail отправителя

#### Returns
Код ошибки

#### `public int `[`FNSendSTLVTag`](#group___receipt_1gae8d1b91626f7e426c133af6f8201addb)`()` <a name="group___receipt_1gae8d1b91626f7e426c133af6f8201addb"></a>

Отправить СТЛВ тег.

Отправляет STLV тег, предварительно сформированный методами [FNBeginSTLVTag](#group___receipt_1ga82f011841669c7750f3a478904fabc35), [FNAddTag](#group___receipt_1ga6cd9c7ec9a5216b1bf9bec08fa084752). После вызова данного метода можно начинать формирование нового STLV-тега при помощи [FNBeginSTLVTag](#group___receipt_1ga82f011841669c7750f3a478904fabc35).

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль пользователя.

Модифицируемые свойства:

* [TLVData](Properties#group___properties_1ga6af40dabb609ba89f9a173f0c09ff563) - пароль пользователя.

#### Returns
Код ошибки

#### `public int `[`FNSendSTLVTagOperation`](#group___receipt_1ga4ff3471a603ce6e63a261af55c312289)`()` <a name="group___receipt_1ga4ff3471a603ce6e63a261af55c312289"></a>

Отправить СТЛВ тег, привязанный к операции.

Отправляет STLV тег, привязанный к операции. Тег должен быть предварительно сформирован методами [FNBeginSTLVTag](#group___receipt_1ga82f011841669c7750f3a478904fabc35), [FNAddTag](#group___receipt_1ga6cd9c7ec9a5216b1bf9bec08fa084752). После вызова данного метода можно начинать формирование нового STLV-тега при помощи [FNBeginSTLVTag](#group___receipt_1ga82f011841669c7750f3a478904fabc35).

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль пользователя.

Модифицируемые свойства:

* [TLVData](Properties#group___properties_1ga6af40dabb609ba89f9a173f0c09ff563).

#### Returns
Код ошибки

#### `public int `[`FNSendTag`](#group___receipt_1ga9e5c46c7c8a5d615bc18b2999180c050)`()` <a name="group___receipt_1ga9e5c46c7c8a5d615bc18b2999180c050"></a>

Отправить произвольный тег в ФН

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора

* [TagNumber](Properties#group___properties_1gabe8221e301f5a8f0a240ba10de05ed5f) - Номер Тега

* [TagType](Properties#group___properties_1ga9d13eb74d5ea42cb2e3a14a7f2ee1822) - Тип Тега

* [TagValueInt](Properties#group___properties_1ga2225c0cc66cd59ff7ae4e3311c98deff) - Значение Тега целое

* [TagValueStr](Properties#group___properties_1gad7a895238bbb2dc60630f7f1107f9ce2) - Значение тега строка

* [TagValueFVLN](Properties#group___properties_1gaec5ab07f394d955b02af1409214e2e66) - Значение тегаFVLN

* [TagValueDateTime](Properties#group___properties_1ga85f591e34184b62d10463f943706c40a) - Значение тега дата время

* [TagValueBin](Properties#group___properties_1gaad248f6356391a221b66b26ab437540e) - Значение тега бинарное

* [TagValueLength](Properties#group___properties_1gab98ffdfbf5de1d6531ef117740378f21) - Длина значения тега

#### Returns
Код ошибки

#### `public int `[`FNSendTagOperation`](#group___receipt_1gadc3db9c80b01f987707491e3d3a05cf5)`()` <a name="group___receipt_1gadc3db9c80b01f987707491e3d3a05cf5"></a>

Отправить тег, привязанный к операции.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора

* [TagNumber](Properties#group___properties_1gabe8221e301f5a8f0a240ba10de05ed5f) - Номер Тега

* [TagType](Properties#group___properties_1ga9d13eb74d5ea42cb2e3a14a7f2ee1822) - Тип Тега

* [TagValueInt](Properties#group___properties_1ga2225c0cc66cd59ff7ae4e3311c98deff) - Значение Тега целое

* [TagValueStr](Properties#group___properties_1gad7a895238bbb2dc60630f7f1107f9ce2) - Значение тега строка

* [TagValueFVLN](Properties#group___properties_1gaec5ab07f394d955b02af1409214e2e66) - Значение тегаFVLN

* [TagValueDateTime](Properties#group___properties_1ga85f591e34184b62d10463f943706c40a) - Значение тега дата время

* [TagValueBin](Properties#group___properties_1gaad248f6356391a221b66b26ab437540e) - Значение тега бинарное

* [TagValueLength](Properties#group___properties_1gab98ffdfbf5de1d6531ef117740378f21) - Длина значения тега

#### Returns
Код ошибки

#### `public int `[`FNSendTLV`](#group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371)`()` <a name="group___receipt_1gaf50ce7dab01716c3e031b4f97e2f3371"></a>

Передать структуру TLV в ФН.

Работает только с онлайн-кассами.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [TLVData](Properties#group___properties_1ga6af40dabb609ba89f9a173f0c09ff563) - данные TLV (Max 250 байт).

#### Returns
Код ошибки

#### `public int `[`FNSendTLVOperation`](#group___receipt_1gab886c26fbb73ec0e2f2bd52f721e9f51)`()` <a name="group___receipt_1gab886c26fbb73ec0e2f2bd52f721e9f51"></a>

Отправить TLV, привязанный к операции.

Передать произвольную TLV структуру, привязанную к операции.

Работает только с онлайн-кассами.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [TLVData](Properties#group___properties_1ga6af40dabb609ba89f9a173f0c09ff563) - данные TLV структуры.

#### Returns
Код ошибки

#### `public int `[`FNStorno`](#group___receipt_1gac34314c231c4acdf3483b35814987be3)`()` <a name="group___receipt_1gac34314c231c4acdf3483b35814987be3"></a>

Сторно ФН

> Deprecated: реализация удалена. Актуальные версии ФФД не поддерживают сторно. 

#### Returns
Код ошибки

#### `public int `[`OpenCheck`](#group___receipt_1ga9e42bf3304c2d0851258c305b8a6d817)`()` <a name="group___receipt_1ga9e42bf3304c2d0851258c305b8a6d817"></a>

Открыть чек.

Метод открывает документ (чек) определённого типа (продажа, покупка, возврат продажи, возврат покупки).

2, 4, 7 и 9. Переводит ККМ в режим 8 или 3.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [CheckType](Properties#group___properties_1ga8c8729c0e051e112febacd4f7f9ee91d) - Тип открываемого документа/чека,

> Deprecated: 

* #SkipPrint - для отключения печати стоит использовать метод

**See also**: [SetDeviceFunction](Properties#group___properties_1gad38c0338a5f5b00ead549886180a122f) с [DFE_SkipAllPrinting](#classclassic__interface_1ae7a20684dc499519c5320949a0dd9f1ba1b68af921c63a316074062164fa648b0)

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`SysAdminCancelCheck`](#group___receipt_1ga2a018a7ab6cb289b1af74fb2048a6e76)`()` <a name="group___receipt_1ga2a018a7ab6cb289b1af74fb2048a6e76"></a>

Отмена чека администратором.

Команда позволяет системному администратору отменить (аннулировать) чек, открытый любым другим оператором, администратором или самим системным администратором. При этом на чеке печатается надпись «ЧЕК АННУЛИРОВАН».

Работает в режиме 8. Переводит ККМ в режим, в котором ККМ была до открытия чека, или в режим 3

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора

#### Returns
Код ошибки


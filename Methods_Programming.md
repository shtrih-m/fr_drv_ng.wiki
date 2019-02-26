## Методы для программирования кассы

### Методы работы с таблицами
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`GetFieldStruct`](#group___programming_1ga972c0449b7ae038a540f1b4ac7b77887)`()`            | Получить структуру поля.
`public int `[`GetTableStruct`](#group___programming_1ga13f81d22b3c18b32d548884355cf1c51)`()`            | Получить структуру таблицы.
`public int `[`InitTable`](#group___programming_1ga355c461118d628569cdaefc37273fb0f)`()`            | Инициализировать таблицы.
`public int `[`ReadTable`](#group___programming_1ga892e4751efdb0742f50ffa2482f60729)`()`            | Прочитать таблицу.
`public int `[`WriteTable`](#group___programming_1ga83df009f846e41e399a47f4e2c843a97)`()`            | Записать таблицу.

### Методы программирования даты/времени ФР
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`ConfirmDate`](#group___programming_1ga8bd2df0f81dea3ff16235b171bd3f31d)`()`            | Подтвердить дату.
`public int `[`SetDate`](#group___programming_1ga59644319c51901ae94b43712c163f024)`()`            | Установить дату.
`public int `[`SetTime`](#group___programming_1gabc5912679480004833dd4efa61902e0a)`()`            | Установить время.

### Другие методы
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`GetDeviceFunction`](#group___programming_1gab37e3173f41c4b596e4ea4468749f5bb)`()`            | Получает значение функции устройства.
`public int `[`ResetSettings`](#group___programming_1ga3d8b1ad5e81a5739ff6826b1c855ee2b)`()`            | Технологическое обнуление.
`public int `[`ResetSummary`](#group___programming_1ga9d1ed8a2fedbf18b62cc9697c4c53183)`()`            | Общее гашение.
`public int `[`SetDeviceFunction`](#group___programming_1gad38c0338a5f5b00ead549886180a122f)`()`            | Установить значение функции устройства.
`public int `[`SetPointPosition`](#group___programming_1gac0be67827455698e26cf42a2e15d8396)`()`            | Установить положение точки.
`public int `[`SetSCPassword`](#group___programming_1ga8b0177e1da1fb2ed3ef482c6604a6835)`()`            | Установить пароль ЦТО.



## Members

#### `public int `[`ConfirmDate`](#group___programming_1ga8bd2df0f81dea3ff16235b171bd3f31d)`()` <a name="group___programming_1ga8bd2df0f81dea3ff16235b171bd3f31d"></a>

Подтвердить дату.

Команда подтверждения программирования даты во внутренних часах ККМ.

Работает только в режиме 6. При успешном выполнении команды переводит ККМ в режим 4.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - устанавливаемая в ККМ дата.

#### Returns
Код ошибки

#### `public int `[`GetDeviceFunction`](#group___programming_1gab37e3173f41c4b596e4ea4468749f5bb)`()` <a name="group___programming_1gab37e3173f41c4b596e4ea4468749f5bb"></a>

Получает значение функции устройства.

Получает свойство функции устройства, в зависимости от свойства [DeviceFunctionNumber](Properties#group___properties_1ga4463bf93339a1df07a4c3d096071151d)

Используемые свойства:

* [DeviceFunctionNumber](Properties#group___properties_1ga4463bf93339a1df07a4c3d096071151d) - Номер функции устройства,

Модифицируемые свойства:

* [ValueOfFunctionInteger](Properties#group___properties_1ga57f9af4b51bc01456abc36c73004ea35) - числовое значение функции

* [ValueOfFunctionString](Properties#group___properties_1gac511c370e60605a9eb1ae2de9db2b23f) - строковое значение функции

#### Returns
Код ошибки

#### `public int `[`GetFieldStruct`](#group___programming_1ga972c0449b7ae038a540f1b4ac7b77887)`()` <a name="group___programming_1ga972c0449b7ae038a540f1b4ac7b77887"></a>

Получить структуру поля.

Команда запроса структуры поля с номером [FieldNumber](Properties#group___properties_1ga4cb689bda2268d0f61303793ed83d373) внутренней таблицы ККМ с номером TableNumber.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [TableNumber](Properties#group___properties_1gad68b86360e0bb5c873486657593dc0d2) - номер таблицы,

* [FieldNumber](Properties#group___properties_1ga4cb689bda2268d0f61303793ed83d373) - номер поля.

Модифицируемые свойства:

* [FieldName](Properties#group___properties_1gaee098ac349bfb2adfeb404151f7906e8) - наименование поля,

* [FieldType](Properties#group___properties_1gac4606d6530ecebd5a3ef1ce16b195a37) - тип поля,

* [FieldSize](Properties#group___properties_1ga7e3f157d28349bac5cdcfb5851610de3) - размер поля в байтах,

* [MINValueOfField](Properties#group___properties_1ga741a2b3527352092cbf617f4061fcf59) - минимальное значение поля,

* [MAXValueOfField](Properties#group___properties_1ga74cddf11c0452fe8becf520cb21078cb) - максимальное значение поля.

#### Returns
Код ошибки

#### `public int `[`GetTableStruct`](#group___programming_1ga13f81d22b3c18b32d548884355cf1c51)`()` <a name="group___programming_1ga13f81d22b3c18b32d548884355cf1c51"></a>

Получить структуру таблицы.

Команда запроса структуры внутренней таблицы ККМ номер TableNumber.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [TableNumber](Properties#group___properties_1gad68b86360e0bb5c873486657593dc0d2) - номер таблицы.

Модифицируемые свойства:

* [TableName](Properties#group___properties_1gaef22f403b4d48bf4bf7b733ab4e65279) - наименование таблицы,

* [RowNumber](Properties#group___properties_1gac048d4ec406d94f795937f6c98cef123) - количество рядов,

* [FieldNumber](Properties#group___properties_1ga4cb689bda2268d0f61303793ed83d373) - количество полей.

#### Returns
Код ошибки

#### `public int `[`InitTable`](#group___programming_1ga355c461118d628569cdaefc37273fb0f)`()` <a name="group___programming_1ga355c461118d628569cdaefc37273fb0f"></a>

Инициализировать таблицы.

Команда инициализации таблиц ККМ значениями «по умолчанию».

Работает в режиме 4 и 16. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

#### Returns
Код ошибки

#### `public int `[`ReadTable`](#group___programming_1ga892e4751efdb0742f50ffa2482f60729)`()` <a name="group___programming_1ga892e4751efdb0742f50ffa2482f60729"></a>

Прочитать таблицу.

Команда читает из внутренней таблицы ККМ с номером [TableNumber](Properties#group___properties_1gad68b86360e0bb5c873486657593dc0d2) из строки с номером [RowNumber](Properties#group___properties_1gac048d4ec406d94f795937f6c98cef123) из поля с номером [FieldNumber](Properties#group___properties_1ga4cb689bda2268d0f61303793ed83d373).

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [TableNumber](Properties#group___properties_1gad68b86360e0bb5c873486657593dc0d2) - номер таблицы,

* [RowNumber](Properties#group___properties_1gac048d4ec406d94f795937f6c98cef123) - номер ряда,

* [FieldNumber](Properties#group___properties_1ga4cb689bda2268d0f61303793ed83d373) - номер поля.

Модифицируемые свойства:

* [ValueOfFieldString](Properties#group___properties_1ga1fdc714fb8b2e2b9bcbb46693df3f0b7) - значение строкового поля,

* [ValueOfFieldInteger](Properties#group___properties_1ga05a9bf198ba74a0e9a073c6b1b98a950) - значение числового поля.

#### Returns
Код ошибки

#### `public int `[`ResetSettings`](#group___programming_1ga3d8b1ad5e81a5739ff6826b1c855ee2b)`()` <a name="group___programming_1ga3d8b1ad5e81a5739ff6826b1c855ee2b"></a>

Технологическое обнуление.

Метод производит операцию технологического обнуления. Технологическое обнуление доступно только после вскрытия пломбы на кожухе ККМ и выполнения последовательности действий, описанных в ремонтной документации на ККМ.

Работает в режиме 9.

#### Returns
Код ошибки

#### `public int `[`ResetSummary`](#group___programming_1ga9d1ed8a2fedbf18b62cc9697c4c53183)`()` <a name="group___programming_1ga9d1ed8a2fedbf18b62cc9697c4c53183"></a>

Общее гашение.

Метод производит общее гашение регистров ККМ.

Работает в режиме 4. Переводит ККМ в режим 7.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора.

#### Returns
Код ошибки

#### `public int `[`SetDate`](#group___programming_1ga59644319c51901ae94b43712c163f024)`()` <a name="group___programming_1ga59644319c51901ae94b43712c163f024"></a>

Установить дату.

Устанавливает дату во внутренних часах ККМ.

Работает только в режимах 4, 7 и 9. Переводит ККМ в режим 6.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [Date](Properties#group___properties_1gac615d3fb1b2a7b1b4c27516bcfbe73ff) - устанавливаемая в ККМ дата.

#### Returns
Код ошибки

#### `public int `[`SetDeviceFunction`](#group___programming_1gad38c0338a5f5b00ead549886180a122f)`()` <a name="group___programming_1gad38c0338a5f5b00ead549886180a122f"></a>

Установить значение функции устройства.

Устаналивиает свойство функции устройства, в зависимости от свойства [DeviceFunctionNumber](Properties#group___properties_1ga4463bf93339a1df07a4c3d096071151d)

Используемые свойства:

* [DeviceFunctionNumber](Properties#group___properties_1ga4463bf93339a1df07a4c3d096071151d) - Номер функции устройства

* [ValueOfFunctionInteger](Properties#group___properties_1ga57f9af4b51bc01456abc36c73004ea35) - числовое значение функции

* [ValueOfFunctionString](Properties#group___properties_1gac511c370e60605a9eb1ae2de9db2b23f) - строковое значение функции

#### Returns
Код ошибки

#### `public int `[`SetPointPosition`](#group___programming_1gac0be67827455698e26cf42a2e15d8396)`()` <a name="group___programming_1gac0be67827455698e26cf42a2e15d8396"></a>

Установить положение точки.

Команда установки положения десятичной точки (опция предназначена только для ККМ без ЭКЛЗ и без ФН).

Работает только в режиме 7. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [PointPosition](Properties#group___properties_1gad35ce9a101ce8cabc9054214d8b7ca54) - признак положения десятичной точки.

#### Returns
Код ошибки

#### `public int `[`SetSCPassword`](#group___programming_1ga8b0177e1da1fb2ed3ef482c6604a6835)`()` <a name="group___programming_1ga8b0177e1da1fb2ed3ef482c6604a6835"></a>

Установить пароль ЦТО.

Метод устанавливает пароль ЦТО. Перед вызовом метода в свойстве SCPassword следует указать текущий пароль ЦТО и заполнить свойство NewSCPassword, в котором указать новый пароль ЦТО.

Метод может вызываться в любом режиме. Не меняет режима ККМ.

Используемые свойства:

* [SCPassword](Properties#group___properties_1ga055b7a4bb233b13f89be9a1f66b64891) - текущий пароль ЦТО

* [NewSCPassword](Properties#group___properties_1gaeaedc9765c92a31541173e1ae5a90927) - новый пароль ЦТО

#### Returns
Код ошибки

#### `public int `[`SetTime`](#group___programming_1gabc5912679480004833dd4efa61902e0a)`()` <a name="group___programming_1gabc5912679480004833dd4efa61902e0a"></a>

Установить время.

Устанавливает время во внутренних часах ККМ.

Работает в режимах 4, 7 и 9. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [Time](Properties#group___properties_1gab79182d92947d482f5416b0869d8ca96) - устанавливаемое в ККМ время,

* [TimeStr](Properties#group___properties_1gaf1b548156a331805cb75ad375a9c01ef) - строковое представление свойства [Time](Properties#group___properties_1gab79182d92947d482f5416b0869d8ca96).

#### Returns
Код ошибки

#### `public int `[`WriteTable`](#group___programming_1ga83df009f846e41e399a47f4e2c843a97)`()` <a name="group___programming_1ga83df009f846e41e399a47f4e2c843a97"></a>

Записать таблицу.

Команда записывает во внутреннюю таблицу ККМ с номером [TableNumber](Properties#group___properties_1gad68b86360e0bb5c873486657593dc0d2) в строку с номером RowNumber в поле с номером [FieldNumber](Properties#group___properties_1ga4cb689bda2268d0f61303793ed83d373) значение [ValueOfFieldString](Properties#group___properties_1ga1fdc714fb8b2e2b9bcbb46693df3f0b7)([ValueOfFieldInteger](Properties#group___properties_1ga05a9bf198ba74a0e9a073c6b1b98a950)).

Работает во всех режимах, кроме режимов 1 и 8. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [TableNumber](Properties#group___properties_1gad68b86360e0bb5c873486657593dc0d2) - номер таблицы,

* [RowNumber](Properties#group___properties_1gac048d4ec406d94f795937f6c98cef123) - номер ряда,

* [FieldNumber](Properties#group___properties_1ga4cb689bda2268d0f61303793ed83d373) - номер поля.

* [ValueOfFieldString](Properties#group___properties_1ga1fdc714fb8b2e2b9bcbb46693df3f0b7) - значение строкового поля,

* [ValueOfFieldInteger](Properties#group___properties_1ga05a9bf198ba74a0e9a073c6b1b98a950) - значение числового поля.

#### Returns
Код ошибки


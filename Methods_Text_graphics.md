# Методы для формирования и печати текста и графики

## Методы печати текста
 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`FinishDocument`](#group___text__graphics_1ga939fe9741bae4603fb126abf9399b314)`()`            | Конец документа.
`public int `[`GetFontMetrics`](#group___text__graphics_1ga360a44e2d7d29d9db09fc268c5cfe539)`()`            | Получить параметры шрифта.
`public int `[`PrintCliche`](#group___text__graphics_1ga46e222a948f46e629abf3cbf937435e6)`()`            | Печать клише.
`public int `[`PrintDocumentTitle`](#group___text__graphics_1ga9fcb7d797dd03a9bcdd1a8d091fe9c3b)`()`            | Печать заголовка документа.
`public int `[`PrintString`](#group___text__graphics_1ga0d640642449312dabb64a9387d69b062)`()`            | Печать cтроки.
`public int `[`PrintStringWithFont`](#group___text__graphics_1gac5e40ec05a7e39f02513805a6f7ca0e6)`()`            | Печать cтроки данным шрифтом.
`public int `[`PrintTrailer`](#group___text__graphics_1ga8c375e67d7c27b62f53675cf6f70d6cd)`()`            | Печать рекламного текста.
`public int `[`PrintWideString`](#group___text__graphics_1ga725eaca6dddeb76eb900288ddde19cb4)`()`            | Печать жирной cтроки.

## Методы печати штрих-кода, qr-кода, графики.

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`Draw`](#group___text__graphics_1ga9fe8909a75929837973918f6828270b8)`()`            | ПечатьКартинки.
`public int `[`DrawEx`](#group___text__graphics_1ga92a372704af2bf572aba3b24cf3b56af)`()`            | **See also**: [Draw](#group___text__graphics_1ga9fe8909a75929837973918f6828270b8)
`public int `[`LoadAndPrint2DBarcode`](#group___text__graphics_1ga444bdaa69dbfaec59edfc2c369d049c1)`()`            | Загрузка и печать двухмерного штрих-кода.
`public int `[`LoadBlockData`](#group___text__graphics_1gafd6614e2fda8cb1f12ebe83702bb7411)`()`            | Загрузить блок данных.
`public int `[`LoadImage`](#group___text__graphics_1gad0d6f3a68c245eb2f2344538ccf9e11b)`()`            | Загрузить картинку.
`public int `[`Print2DBarcode`](#group___text__graphics_1ga3f44da1d9ef61dfd488ae5a91ef2378c)`()`            | Печать двухмерного штрих-кода.
`public int `[`PrintBarCode`](#group___text__graphics_1gae0cf3dbe4168e844d0a146545021ba81)`()`            | Напечатать штрихкод.
`public int `[`PrintBarcodeLine`](#group___text__graphics_1ga5a19e7e0593b11752c67db3ed75acf63)`()`            | Печать штрих-кода линией.
`public int `[`PrintLine`](#group___text__graphics_1ga822f62333ad62e9e0bc861a12da07f9f)`()`            | Печать линии методом печати графической линии.

## Members

#### `public int `[`Draw`](#group___text__graphics_1ga9fe8909a75929837973918f6828270b8)`()` <a name="group___text__graphics_1ga9fe8909a75929837973918f6828270b8"></a>

ПечатьКартинки.

Печатает загруженную в ККМ картинку на чеке. Картинка загружается в ККМ через вызов метода [LoadImage](#group___text__graphics_1gad0d6f3a68c245eb2f2344538ccf9e11b).

Метод может вызываться в любом режиме.Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [FirstLineNumber](Properties#group___properties_1ga30273c8603305862c127c17416f34917) - Номер линии пикселей исходной картинки, которая будет первой в диапазоне выводимых на печать.

* [LastLineNumber](Properties#group___properties_1ga744b69023c66e796342399773d14a113) - Номер линии пикселей исходной картинки, которая будет последней в диапазоне выводимых на печать.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

#### Returns
Код ошибки

#### `public int `[`DrawEx`](#group___text__graphics_1ga92a372704af2bf572aba3b24cf3b56af)`()` <a name="group___text__graphics_1ga92a372704af2bf572aba3b24cf3b56af"></a>

**See also**: [Draw](#group___text__graphics_1ga9fe8909a75929837973918f6828270b8)

#### `public int `[`FinishDocument`](#group___text__graphics_1ga939fe9741bae4603fb126abf9399b314)`()` <a name="group___text__graphics_1ga939fe9741bae4603fb126abf9399b314"></a>

Конец документа.

Этот метод печатает клише с рекламным текстом или без в соответствии с настройками свойства FinishDocumentMode и отрезает чек.

Любой, кроме режимов 11, 12 и 14. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [FinishDocumentMode](Properties#group___properties_1ga01a900ae13f1fdd3c6ad2d5c9f594e9a) - режим завершения документа.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`GetFontMetrics`](#group___text__graphics_1ga360a44e2d7d29d9db09fc268c5cfe539)`()` <a name="group___text__graphics_1ga360a44e2d7d29d9db09fc268c5cfe539"></a>

Получить параметры шрифта.

Метод запрашивает параметры шрифта FontType.

Метод может вызываться в любом режиме. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль системного администратора,

* [FontType](Properties#group___properties_1ga531c8f124e4e5e5d5bdffaa9cbd6db4d) - тип шрифта.

Модифицируемые свойства:

* [PrintWidth](Properties#group___properties_1ga35d9d2f39eff42283b9815d452292668) - ширина области печати,

* [CharWidth](Properties#group___properties_1ga4e6d15d56faa0c35b8407a403ef673f8) - ширина символа,

* [CharHeight](Properties#group___properties_1ga6c185a72fe9bc2d870c460b8422b3868) - высота символа,

* [FontCount](Properties#group___properties_1gad778b2d8a5b80cc261a2a7d98eff8ff1) - количество встроенных шрифтов.

#### Returns
Код ошибки

#### `public int `[`LoadAndPrint2DBarcode`](#group___text__graphics_1ga444bdaa69dbfaec59edfc2c369d049c1)`()` <a name="group___text__graphics_1ga444bdaa69dbfaec59edfc2c369d049c1"></a>

Загрузка и печать двухмерного штрих-кода.

Метод загружает и печатает двухмерный штрихкод

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль для метода

* [BarCode](Properties#group___properties_1ga4b92dbeea0587cfc982db96e7a1dab3a) - Данные штрихкода

* [BarcodeType](Properties#group___properties_1gaf910ba9077524c95e29fc7a5c2e66e6b)- Задает тип штрих-кода

* [BarcodeStartBlockNumber](Properties#group___properties_1gafa9e3d69d6f11d9872fb8ea9e2ed20a5) - Номер начального блока

* [BarcodeParameter1](Properties#group___properties_1gad22bb8addd2009d32a7c0e634a87bdc9) - Параметр штрих-кода1

* [BarcodeParameter2](Properties#group___properties_1ga3f41517cc7af9d527ca263ed686c2671) - Параметр штрих-кода2

* [BarcodeParameter3](Properties#group___properties_1ga9bf642228f289326d3c9a524876b4b7b) - Параметр штрих-кода3

* [BarcodeParameter4](Properties#group___properties_1ga9ad6225ae554c470a8b663c450b89527) - Параметр штрих-кода4

* [BarcodeParameter5](Properties#group___properties_1ga273087d96bff363719e6553794b81b52) - Параметр штрих-кода5

* [BarcodeAlignment](Properties#group___properties_1gaa856db022cefb02162c91ba32804fe63) - Задает выравнивание штрих-кода

Номер параметра  |PDF417  |DATAMATRIX  |AZTEC  |QR Code
--------- | --------- | --------- | --------- | ---------
1  |Number of columns  |Encoding scheme  |Encoding scheme  |Version,0=auto; 40 (max)
2  |Number of rows  |Rotate  |-  |Mask; 8 (max)
3  |Width of module  |Dot size  |Dot size  |Dot size; 3...8
4  |Module height  |Symbol size  |Symbol size  |-
5  |Error correction level  |-  |Error correction level  |Error correction level; 0...3=L,M,Q,H

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован

#### Returns
Код ошибки

#### `public int `[`LoadBlockData`](#group___text__graphics_1gafd6614e2fda8cb1f12ebe83702bb7411)`()` <a name="group___text__graphics_1gafd6614e2fda8cb1f12ebe83702bb7411"></a>

Загрузить блок данных.

Загружает блок данных двухмерного штрихкода для дальнейшей печати методом [Print2DBarcode](#group___text__graphics_1ga3f44da1d9ef61dfd488ae5a91ef2378c)

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - Пароль для исполнения метода драйвера

* [BlockType](Properties#group___properties_1ga0c12d5550a8d81180bcb43fa4b14093e) - Тип блока (0 - данные двухмерного штрих-кода)

* [BlockNumber](Properties#group___properties_1ga76d4dacae9956518c656467fd28ca820) - Порядковый номер блока (0-127)

* [BlockData](Properties#group___properties_1gafcbf4dd6dd67abe7ea7666a64a6cac00) - данные, допустимый размер 1-64 байта

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

#### Returns
Код ошибки

#### `public int `[`LoadImage`](#group___text__graphics_1gad0d6f3a68c245eb2f2344538ccf9e11b)`()` <a name="group___text__graphics_1gad0d6f3a68c245eb2f2344538ccf9e11b"></a>

Загрузить картинку.

Загружает картинку из файла.

Работает в любом режиме, не меняет режим

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [FileName](Properties#group___properties_1gad386d85fb8b46c18bdf5625d110152bb) - Путь к файлу с изображением,

* [CenterImage](Properties#group___properties_1ga9de6fb1ff0d1d153c45c79118fc9f71b) - центрировать изображение,

* [ShowProgress](#group___text__graphics_1gaaefa0960a59890f92368f03fb796e26b) - показывать прогресс.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [FirstLineNumber](Properties#group___properties_1ga30273c8603305862c127c17416f34917) - Номер линии пикселей исходной картинки, которая будет первой в диапазоне выводимых на печать.

* [LastLineNumber](Properties#group___properties_1ga744b69023c66e796342399773d14a113) - Номер линии пикселей исходной картинки, которая будет последней в диапазоне выводимых на печать.

#### Returns
Код ошибки

#### `public int `[`Print2DBarcode`](#group___text__graphics_1ga3f44da1d9ef61dfd488ae5a91ef2378c)`()` <a name="group___text__graphics_1ga3f44da1d9ef61dfd488ae5a91ef2378c"></a>

Печать двухмерного штрих-кода.

Метод печатает двухмерный штрихкод, загруженный ранее c помощью метода [LoadBlockData](#group___text__graphics_1gafd6614e2fda8cb1f12ebe83702bb7411).

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль для метода

* [BarcodeType](Properties#group___properties_1gaf910ba9077524c95e29fc7a5c2e66e6b)- Задает тип штрих-кода

* [BarcodeDataLength](Properties#group___properties_1gad9682d5c5819f7aff03e055873e6db48) - Длина данных штрих-кода

* [BarcodeStartBlockNumber](Properties#group___properties_1gafa9e3d69d6f11d9872fb8ea9e2ed20a5) - Номер начального блока

* [BarcodeParameter1](Properties#group___properties_1gad22bb8addd2009d32a7c0e634a87bdc9) - Параметр штрих-кода1

* [BarcodeParameter2](Properties#group___properties_1ga3f41517cc7af9d527ca263ed686c2671) - Параметр штрих-кода2

* [BarcodeParameter3](Properties#group___properties_1ga9bf642228f289326d3c9a524876b4b7b) - Параметр штрих-кода3

* [BarcodeParameter4](Properties#group___properties_1ga9ad6225ae554c470a8b663c450b89527) - Параметр штрих-кода4

* [BarcodeParameter5](Properties#group___properties_1ga273087d96bff363719e6553794b81b52) - Параметр штрих-кода5

* [BarcodeAlignment](Properties#group___properties_1gaa856db022cefb02162c91ba32804fe63) - Задает выравнивание штрих-кода

Номер параметра  |PDF417  |DATAMATRIX  |AZTEC  |QR Code
--------- | --------- | --------- | --------- | ---------
1  |Number of columns  |Encoding scheme  |Encoding scheme  |Version,0=auto; 40 (max)
2  |Number of rows  |Rotate  |-  |Mask; 8 (max)
3  |Width of module  |Dot size  |Dot size  |Dot size; 3...8
4  |Module height  |Symbol size  |Symbol size  |-
5  |Error correction level  |-  |Error correction level  |Error correction level; 0...3=L,M,Q,H

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован

#### Returns
Код ошибки

#### `public int `[`PrintBarCode`](#group___text__graphics_1gae0cf3dbe4168e844d0a146545021ba81)`()` <a name="group___text__graphics_1gae0cf3dbe4168e844d0a146545021ba81"></a>

Напечатать штрихкод.

Печатает штрихкод EAN13 на чеке.

Работает во всех режимах. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [BarCode](Properties#group___properties_1ga4b92dbeea0587cfc982db96e7a1dab3a) - штрихкод EAN-13, печатаемый на чеке.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

#### Returns
Код ошибки

#### `public int `[`PrintBarcodeLine`](#group___text__graphics_1ga5a19e7e0593b11752c67db3ed75acf63)`()` <a name="group___text__graphics_1ga5a19e7e0593b11752c67db3ed75acf63"></a>

Печать штрих-кода линией.

Метод печатает штрих-код при помощи команды печати линии.

Используемые свойства:

* [BarCode](Properties#group___properties_1ga4b92dbeea0587cfc982db96e7a1dab3a) - Данные штрих-кода. Ширина данных зависит от принтера.

* [LineNumber](Properties#group___properties_1gad0a811b2f409073c515f133a987b4121) - Задает высоту штрих-кода в точках.

* [BarcodeType](Properties#group___properties_1gaf910ba9077524c95e29fc7a5c2e66e6b)- Задает тип штрих-кода.

* [BarWidth](Properties#group___properties_1ga5ac91eeb16ee2b4d1dbf05d2a17a193b) - Задает высоту штрих-кода в точках.

* [BarcodeAlignment](Properties#group___properties_1gaa856db022cefb02162c91ba32804fe63) - Задает выравнивание штрих-кода.

* [PrintBarcodeText](Properties#group___properties_1ga3b4e13e831759297a0818e4b0ba8f8f3) - Свойство задает способ печати текста штрих-кода

* [FontType](Properties#group___properties_1ga531c8f124e4e5e5d5bdffaa9cbd6db4d) - Шрифт для печати текста штрих-кода

* [SwapBytesMode](Properties#group___properties_1gaf01e4c0410b7684daf7fef29eb54cb07) - Режим переворачивания байт

* [LineSwapBytes](Properties#group___properties_1gad1556a7bba81b678e3e89292f30ce367) - Переворачивать байты(если SwapBytesMode - 2)

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`PrintCliche`](#group___text__graphics_1ga46e222a948f46e629abf3cbf937435e6)`()` <a name="group___text__graphics_1ga46e222a948f46e629abf3cbf937435e6"></a>

Печать клише.

Метод служит для печати клише.

Любой, кроме режимов 11, 12 и 14. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`PrintDocumentTitle`](#group___text__graphics_1ga9fcb7d797dd03a9bcdd1a8d091fe9c3b)`()` <a name="group___text__graphics_1ga9fcb7d797dd03a9bcdd1a8d091fe9c3b"></a>

Печать заголовка документа.

ККМ предоставляет возможность оформлять любые отчетные документы, не входящие в список отчетов ККМ. Для этого используется метод PrintDocumentTitle. Команда инкрементирует сквозной номер документа. Остальные строки отчета можно формировать печатью строк.

Работает в режимах 2, 3, 4, 7 и 9. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [DocumentName](Properties#group___properties_1ga23255d12354d740aa5950ae7c319ccaf) - наименование документа – строка символов в кодировке WIN1251, печатаемых в заголовке документа,

* [DocumentNumber](Properties#group___properties_1gaccf93f1f9c3126d523ebfbb9a198ff59) - номер документа.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [OpenDocumentNumber](Properties#group___properties_1ga082b090db914cc21878bc6b4fa5f429a) - cквозной номер последнего документа ККМ.

#### Returns
Код ошибки

#### `public int `[`PrintLine`](#group___text__graphics_1ga822f62333ad62e9e0bc861a12da07f9f)`()` <a name="group___text__graphics_1ga822f62333ad62e9e0bc861a12da07f9f"></a>

Печать линии методом печати графической линии.

Каждый бит во входных данных соответствует пикселю в точке.

Используемые свойства:

* [LineData](Properties#group___properties_1ga5bb24c678cca8db303569a2164c605f8) - Строка символов, в которую были преобразованы точки линии.

* [LineNumber](Properties#group___properties_1gad0a811b2f409073c515f133a987b4121) - Задает высоту (количество повторов линии по вертикали)

* [SwapBytesMode](Properties#group___properties_1gaf01e4c0410b7684daf7fef29eb54cb07) - Режим переворачивания байт

* [LineSwapBytes](Properties#group___properties_1gad1556a7bba81b678e3e89292f30ce367) - Переворачивать байты(если SwapBytesMode - 2)

* [DelayedPrint](Properties#group___properties_1gab17493ec9f1255323f90696b3ef83a79) - Отложенная печать

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`PrintString`](#group___text__graphics_1ga0d640642449312dabb64a9387d69b062)`()` <a name="group___text__graphics_1ga0d640642449312dabb64a9387d69b062"></a>

Печать cтроки.

Метод служит для печати строки символов на чековой ленте и/или на контрольной ленте (в операционном журнале).

Любой, кроме режимов 11, 12 и 14. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [UseReceiptRibbon](Properties#group___properties_1ga68f90c0a96ac48b90b078d1a02bb47b9) - признак операции с чековой лентой,

* [UseJournalRibbon](Properties#group___properties_1ga388b9d3758d551e62bf07a981ae564ab) - признак операции с лентой операционного журнала,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - строка символов (длиной не более 249) кодовой таблицы WIN1251 для печати.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`PrintStringWithFont`](#group___text__graphics_1gac5e40ec05a7e39f02513805a6f7ca0e6)`()` <a name="group___text__graphics_1gac5e40ec05a7e39f02513805a6f7ca0e6"></a>

Печать cтроки данным шрифтом.

Метод служит для печати строки символов на чековой ленте и/или на контрольной ленте (в операционном журнале) неким шрифтом из набора шрифтов.

Любой, кроме режимов 11, 12 и 14. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [UseReceiptRibbon](Properties#group___properties_1ga68f90c0a96ac48b90b078d1a02bb47b9) - признак операции с чековой лентой,

* [UseJournalRibbon](Properties#group___properties_1ga388b9d3758d551e62bf07a981ae564ab) - признак операции с лентой операционного журнала,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - строка символов (длиной не более 248) кодовой таблицы WIN1251 для печати,

* [FontType](Properties#group___properties_1ga531c8f124e4e5e5d5bdffaa9cbd6db4d) - тип шрифта при печати строки.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`PrintTrailer`](#group___text__graphics_1ga8c375e67d7c27b62f53675cf6f70d6cd)`()` <a name="group___text__graphics_1ga8c375e67d7c27b62f53675cf6f70d6cd"></a>

Печать рекламного текста.

Этот метод печатает рекламный текст исходя из собственных настроек ККМ.

Любой, кроме режимов 11, 12 и 14. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`PrintWideString`](#group___text__graphics_1ga725eaca6dddeb76eb900288ddde19cb4)`()` <a name="group___text__graphics_1ga725eaca6dddeb76eb900288ddde19cb4"></a>

Печать жирной cтроки.

Метод служит для печати строки символов на чековой ленте и/или на контрольной ленте (в операционном журнале) жирным шрифтом.

Любой, кроме режимов 11, 12 и 14. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [UseReceiptRibbon](Properties#group___properties_1ga68f90c0a96ac48b90b078d1a02bb47b9) - признак операции с чековой лентой,

* [UseJournalRibbon](Properties#group___properties_1ga388b9d3758d551e62bf07a981ae564ab) - признак операции с лентой операционного журнала,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - строка символов (длиной не более 249) кодовой таблицы WIN1251 для печати.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки


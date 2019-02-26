## Устаревшие методы формирования чека

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`Buy`](#group___receipt__old_1ga52404824a9fcd8b525b5ebeb64101310)`()`            | Покупка.
`public int `[`Charge`](#group___receipt__old_1ga1f9b0598060c53a6cb2c0d413d389548)`()`            | Надбавка.
`public int `[`CloseCheck`](#group___receipt__old_1ga766411b6ec3bfb6be20c26fcd48dd306)`()`            | Закрыть чек.
`public int `[`CloseCheckEx`](#group___receipt__old_1ga6f4ca677f977482f36bafbd1288891f6)`()`            | Расширенное закрытие чека.
`public int `[`Discount`](#group___receipt__old_1ga2b3b351f6d672365a82f2426a8a26d27)`()`            | Скидка.
`public int `[`RepeatDocument`](#group___receipt__old_1ga742cab8be28684bbaa13cddf7b0b8a78)`()`            | Повторить документ.
`public int `[`ReturnBuy`](#group___receipt__old_1ga51e4d054109f48098fa6547867a1868e)`()`            | Возврат покупки.
`public int `[`ReturnSale`](#group___receipt__old_1ga45e2bebe8f9b98a46ce2e00654eb9419)`()`            | Возврат продажи.
`public int `[`Sale`](#group___receipt__old_1ga224d999af97b43dbdb7073998c385d2f)`()`            | Продажа.
`public int `[`Storno`](#group___receipt__old_1ga9a93b6de070866fbe1ad5bdae13341bc)`()`            | Сторно.
`public int `[`StornoCharge`](#group___receipt__old_1ga87bc6e16db9643b0f861d2384f6d9c39)`()`            | Сторно надбавки.
`public int `[`StornoDiscount`](#group___receipt__old_1ga3787251c60256a2f9c2d3d15ce7ff534)`()`            | Сторно скидки.

## Members

#### `public int `[`Buy`](#group___receipt__old_1ga52404824a9fcd8b525b5ebeb64101310)`()` <a name="group___receipt__old_1ga52404824a9fcd8b525b5ebeb64101310"></a>

Покупка.

Команда производит регистрацию покупки.

2, 4, 7, 8 (если статус 8-го режима ККМ=1) и 9.Переводит ККМ в режим 8 подрежим 1 или 3.

> Количество округляется до 3 знаков после запятой.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Quantity](Properties#group___properties_1gae814bb9f78a2fe4e9add2ddbec374975) - количество товара(3 знака после запятой),

* [Price](Properties#group___properties_1gac626984dc492a9261fe787c046582a29) - цена за единицу товара(в копейках),

* [Department](Properties#group___properties_1ga25e8f3455a02458e60cbd624000c751b) - номер отдела (секции),

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - 1-ый номер налоговой группы,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - 2-ой номер налоговой группы,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - 3-ий номер налоговой группы,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - 4-ый номер налоговой группы,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - строка символов для печати на чеке в строке, идущей перед строкой, содержащей цену(сумму) и/или количество.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

> Deprecated: Для онлайн-касс лучше использовать метод [FNOperation](Methods_receipt#group___receipt_1ga213cfe07a2309cb0bfc00ca58f984ab4).

#### `public int `[`Charge`](#group___receipt__old_1ga1f9b0598060c53a6cb2c0d413d389548)`()` <a name="group___receipt__old_1ga1f9b0598060c53a6cb2c0d413d389548"></a>

Надбавка.

Метод регистрирует надбавку на денежную сумму.

8. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - денежная сумма, на которую регистрируется надбавка,

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - 1-ый номер налоговой группы,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - 2-ой номер налоговой группы,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - 3-ий номер налоговой группы,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - 4-ый номер налоговой группы,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - Строка символов для печати на чеке в строке, идущей перед строкой, содержащей цену(сумму) и/или количество.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`CloseCheck`](#group___receipt__old_1ga766411b6ec3bfb6be20c26fcd48dd306)`()` <a name="group___receipt__old_1ga766411b6ec3bfb6be20c26fcd48dd306"></a>

Закрыть чек.

Метод производит закрытие чека комбинированным типом оплаты с вычислением налогов и суммы сдачи.

Работает в режиме 8. Переводит ККМ в режим 2 или 3.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - сумма наличных клиента,

* [Summ2](Properties#group___properties_1gae72561e31be15f48c238c6d405237446) - сумма клиента типа оплаты 2,

* [Summ3](Properties#group___properties_1ga6aa74e872033dd4becbfb8a7eb10fec8) - сумма клиента типа оплаты 3,

* [Summ4](Properties#group___properties_1ga1427c65b8ab695dc9acfe81b6ad29a7c) - сумма клиента типа оплаты 4,

* [DiscountOnCheck](Properties#group___properties_1ga72dd817a0379223b6386aab0a6f31154) - Скидка на чек,

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - 1-ый номер налоговой группы,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - 2-ой номер налоговой группы,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - 3-ий номер налоговой группы,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - 4-ый номер налоговой группы,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - Строка символов для печати на чеке в строке, идущей перед строкой, содержащей сумму.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [Change](Properties#group___properties_1ga26a131727825b870ea7565e8c4b7c202) - сдача.

#### Returns
Код ошибки

> Deprecated: Для онлайн-касс лучше использовать метод [FNCloseCheckEx](Methods_receipt#group___receipt_1ga8f0dab763204209edd8f164f9ef5493b).

#### `public int `[`CloseCheckEx`](#group___receipt__old_1ga6f4ca677f977482f36bafbd1288891f6)`()` <a name="group___receipt__old_1ga6f4ca677f977482f36bafbd1288891f6"></a>

Расширенное закрытие чека.

Метод производит закрытие чека комбинированным типом оплаты с вычислением налогов и суммы сдачи.

Работает в режиме 8. Переводит ККМ в режим 2 или 3.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - сумма наличных клиента,

* [Summ2](Properties#group___properties_1gae72561e31be15f48c238c6d405237446) - сумма клиента типа оплаты 2,

* [Summ3](Properties#group___properties_1ga6aa74e872033dd4becbfb8a7eb10fec8) - сумма клиента типа оплаты 3,

* [Summ4](Properties#group___properties_1ga1427c65b8ab695dc9acfe81b6ad29a7c) - сумма клиента типа оплаты 4,

* [Summ5](Properties#group___properties_1gaaa413f918ef3ce78926c42b4849aaae5) - сумма клиента типа оплаты 5,

* [Summ6](Properties#group___properties_1gacadcc50af0653404274b90cd6aa16f1c) - сумма клиента типа оплаты 6,

* [Summ7](Properties#group___properties_1gabcf5ffaf4ad76016ce20f3e73c361796) - сумма клиента типа оплаты 7,

* [Summ8](Properties#group___properties_1gad0454ca0bbf08b3afd37d2eb0570b254) - сумма клиента типа оплаты 8,

* [Summ9](Properties#group___properties_1gaa25f0adf4dd0ef8493899cfdefaede2d) - сумма клиента типа оплаты 9,

* [Summ10](Properties#group___properties_1gac32b675993b12f9f363654ed6f883dc0) - сумма клиента типа оплаты 10,

* [Summ11](Properties#group___properties_1ga7fd22c7997758962c197d46de61eeffe) - сумма клиента типа оплаты 11,

* [Summ12](Properties#group___properties_1ga938dad2c1564af35e514989dc4296625) - сумма клиента типа оплаты 12,

* [Summ13](Properties#group___properties_1ga61a458c2448665929f94045992b4f7fe) - сумма клиента типа оплаты 13,

* [Summ14](Properties#group___properties_1ga5bccaa379c46bbb5a49b0ff18167156d) - сумма клиента типа оплаты 14,

* [Summ15](Properties#group___properties_1ga1d5b05fefc64523cc5de518e30703951) - сумма клиента типа оплаты 15,

* [Summ16](Properties#group___properties_1gab578653a3da1248e92b5c4a1e572446c) - сумма клиента типа оплаты 16,

* [DiscountOnCheck](Properties#group___properties_1ga72dd817a0379223b6386aab0a6f31154) - Скидка на чек,

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - 1-ый номер налоговой группы,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - 2-ой номер налоговой группы,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - 3-ий номер налоговой группы,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - 4-ый номер налоговой группы,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - Строка символов для печати на чеке в строке, идущей перед строкой, содержащей сумму.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован,

* [Change](Properties#group___properties_1ga26a131727825b870ea7565e8c4b7c202) - сдача.

#### Returns
Код ошибки

> Deprecated: Для онлайн-касс лучше использовать метод [FNCloseCheckEx](Methods_receipt#group___receipt_1ga8f0dab763204209edd8f164f9ef5493b).

#### `public int `[`Discount`](#group___receipt__old_1ga2b3b351f6d672365a82f2426a8a26d27)`()` <a name="group___receipt__old_1ga2b3b351f6d672365a82f2426a8a26d27"></a>

Скидка.

Метод регистрирует скидку на сумму, задаваемую в свойстве [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29), с вычислением налогов.

Работает в режиме 8. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - денежная сумма, на которую регистрируется скидка,

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - 1-ый номер налоговой группы,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - 2-ой номер налоговой группы,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - 3-ий номер налоговой группы,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - 4-ый номер налоговой группы,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - Строка символов для печати на чеке в строке, идущей перед строкой, содержащей цену(сумму) и/или количество.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`RepeatDocument`](#group___receipt__old_1ga742cab8be28684bbaa13cddf7b0b8a78)`()` <a name="group___receipt__old_1ga742cab8be28684bbaa13cddf7b0b8a78"></a>

Повторить документ.

Метод выводит на печать копию последнего закрытого документа продажи, покупки, возврата продажи и возврата покупки. Фискальный логотип на таком документе не печатается. В конце документа выводится надпись «ПОВТОР ДОКУМЕНТА».

Работает в режимах 2 и 3. Переводит ККМ в режим 3, если кончились 24 часа.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`ReturnBuy`](#group___receipt__old_1ga51e4d054109f48098fa6547867a1868e)`()` <a name="group___receipt__old_1ga51e4d054109f48098fa6547867a1868e"></a>

Возврат покупки.

Команда производит регистрацию возврата покупки.

2, 4, 7, 8 (если статус 8-го режима ККМ=1) и 9.Переводит ККМ в режим 8 подрежим 1 или 3.

> Количество округляется до 3 знаков после запятой.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Quantity](Properties#group___properties_1gae814bb9f78a2fe4e9add2ddbec374975) - количество товара(3 знака после запятой),

* [Price](Properties#group___properties_1gac626984dc492a9261fe787c046582a29) - цена за единицу товара(в копейках),

* [Department](Properties#group___properties_1ga25e8f3455a02458e60cbd624000c751b) - номер отдела (секции),

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - 1-ый номер налоговой группы,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - 2-ой номер налоговой группы,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - 3-ий номер налоговой группы,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - 4-ый номер налоговой группы,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - строка символов для печати на чеке в строке, идущей перед строкой, содержащей цену(сумму) и/или количество.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

> Deprecated: Для онлайн-касс лучше использовать метод [FNOperation](Methods_receipt#group___receipt_1ga213cfe07a2309cb0bfc00ca58f984ab4).

#### `public int `[`ReturnSale`](#group___receipt__old_1ga45e2bebe8f9b98a46ce2e00654eb9419)`()` <a name="group___receipt__old_1ga45e2bebe8f9b98a46ce2e00654eb9419"></a>

Возврат продажи.

Возврат продажи – торговая операция, при которой товар возвращается от клиента к оператору, а деньги – в обратном направлении: от оператора к клиенту. Команда производит регистрацию возврата продажи определенного количества товара в определенную секцию с вычислением налогов (см. «Инструкцию по эксплуатации»/«Руководство оператора») без закрытия чека.

Работает в режимах 2 (проверка на окончание 24 часов производится запросом из ФП до выполнения операции), 4, 7, 8 (если статус 8-го режима ККМ=2) и 9. Переводит ККМ в режим 8 подрежим 2, или из режима 2 в режим 3 при истечении 24 часов смены.

> Количество округляется до 3 знаков после запятой.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Quantity](Properties#group___properties_1gae814bb9f78a2fe4e9add2ddbec374975) - количество товара(3 знака после запятой),

* [Price](Properties#group___properties_1gac626984dc492a9261fe787c046582a29) - цена за единицу товара(в копейках),

* [Department](Properties#group___properties_1ga25e8f3455a02458e60cbd624000c751b) - номер отдела(секции),

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - налог1,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - налог2,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - налог3,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - налог4,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - строка для печати.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

> Deprecated: Для онлайн-касс лучше использовать метод [FNOperation](Methods_receipt#group___receipt_1ga213cfe07a2309cb0bfc00ca58f984ab4).

#### `public int `[`Sale`](#group___receipt__old_1ga224d999af97b43dbdb7073998c385d2f)`()` <a name="group___receipt__old_1ga224d999af97b43dbdb7073998c385d2f"></a>

Продажа.

Продажа – торговая операция, при которой товар перемещается от оператора к клиенту, а деньги – в обратном направлении: от клиента к оператору.

Работает в режимах 2, 4, 7, 8 (если статус 8-го режима ККМ = 0) и 9. Переводит ККМ в режим 8 подрежим 0, или из режима 2 в режим 3 при истечении 24 часов смены.

> Количество округляется до 3 знаков после запятой.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Quantity](Properties#group___properties_1gae814bb9f78a2fe4e9add2ddbec374975) - количество товара(3 знака после запятой),

* [Price](Properties#group___properties_1gac626984dc492a9261fe787c046582a29) - цена за единицу товара(в копейках),

* [Department](Properties#group___properties_1ga25e8f3455a02458e60cbd624000c751b) - номер отдела (секции),

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - 1-ый номер налоговой группы,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - 2-ой номер налоговой группы,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - 3-ий номер налоговой группы,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - 4-ый номер налоговой группы,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - строка символов для печати на чеке в строке, идущей перед строкой, содержащей цену(сумму) и/или количество.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb)

#### Returns
Код ошибки

> Deprecated: Для онлайн-касс лучше использовать метод [FNOperation](Methods_receipt#group___receipt_1ga213cfe07a2309cb0bfc00ca58f984ab4).

#### `public int `[`Storno`](#group___receipt__old_1ga9a93b6de070866fbe1ad5bdae13341bc)`()` <a name="group___receipt__old_1ga9a93b6de070866fbe1ad5bdae13341bc"></a>

Сторно.

Регистрация сторно определенного количества товара в определенную секцию с вычислением налогов без закрытия чека.

Работает в режиме 8. Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Quantity](Properties#group___properties_1gae814bb9f78a2fe4e9add2ddbec374975) - количество товара,

* [Price](Properties#group___properties_1gac626984dc492a9261fe787c046582a29) - цена за единицу товара.,

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - 1-ый номер налоговой группы,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - 2-ой номер налоговой группы,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - 3-ий номер налоговой группы,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - 4-ый номер налоговой группы,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - Строка символов для печати на чеке в строке, идущей перед строкой, содержащей цену(сумму) и/или количество.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`StornoCharge`](#group___receipt__old_1ga87bc6e16db9643b0f861d2384f6d9c39)`()` <a name="group___receipt__old_1ga87bc6e16db9643b0f861d2384f6d9c39"></a>

Сторно надбавки.

Метод регистрирует сторно надбавки на сумму, задаваемую в свойстве Summ1, с вычислением налогов.

Работает в режиме 8, если до этого в смене была сделана операция «Надбавка». Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - денежная сумма, на которую регистрируется сторно скидки,

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - 1-ый номер налоговой группы,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - 2-ой номер налоговой группы,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - 3-ий номер налоговой группы,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - 4-ый номер налоговой группы,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - Строка символов для печати на чеке в строке, идущей перед строкой, содержащей цену(сумму) и/или количество.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки

#### `public int `[`StornoDiscount`](#group___receipt__old_1ga3787251c60256a2f9c2d3d15ce7ff534)`()` <a name="group___receipt__old_1ga3787251c60256a2f9c2d3d15ce7ff534"></a>

Сторно скидки.

Метод регистрирует сторно скидки на сумму, задаваемую в свойстве [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29), с вычислением налогов.

Работает в режиме 8, если до этого в смене была сделана операция «Скидка». Не меняет режима ККМ.

Используемые свойства:

* [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) - пароль оператора,

* [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29) - денежная сумма, на которую регистрируется сторно скидки,

* [Tax1](Properties#group___properties_1ga3b9ea82ac2519a8e9d835df83ec7a5b1) - 1-ый номер налоговой группы,

* [Tax2](Properties#group___properties_1gab3463493b1f908451766ff50536680c2) - 2-ой номер налоговой группы,

* [Tax3](Properties#group___properties_1ga27a6a3f63052954ba8bf8743bd6e1fea) - 3-ий номер налоговой группы,

* [Tax4](Properties#group___properties_1ga12902f137b37325f78b19a17f9b5b1a8) - 4-ый номер налоговой группы,

* [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5) - Строка символов для печати на чеке в строке, идущей перед строкой, содержащей цену(сумму) и/или количество.

Модифицируемые свойства:

* [OperatorNumber](Properties#group___properties_1ga3a66e87b5b90efab035ce356125493bb) - порядковый номер оператора, чей пароль был использован.

#### Returns
Код ошибки


- [Как установить связь с ФР](#Connect)
- [Как разорвать связь с ФР](#Disconnect)
- [Как получить описание ошибки, которую вернул ФР](#Error)
- [Как узнать состояние ФР](#Mode)
- [Как напечатать чек продажи](#Sale)
- [Как напечатать отчет с гашением/без гашения](#Report)
- [Как сделать внесение/выплату на ФР](#Income)
- [В каком случае необходимо дожидаться окончания печати](#WaitForPrint)
- [Печать текстовых строк до, после и внутри чека](#PrintString)
- [Как поменять значение в таблицах ФР](#EditTable)

### <a name="Connect">Как установить связь с ФР</a>
 Связь с ФР устанавливается методом [Connect](Methods#group___base_methods_1ga7f085c5c6bf3ece7d6ed2b7c61f7bcdf)  
Предварительно нужно заполнить свойства, отвечающие за параметры связи по TCP или COM-порту.  
[Пример](Пример.-Установить-связь.)
### <a name="Disconnect">Как разорвать связь с ФР</a>
Связь с ФР разрывается методом [Disconnect](Methods#group___base_methods_1ga11d8f7dc7749e3c5a2513621c1fc05e9).  
```C++
classic_interface ci;
int ret = ci.Disconnect();
if (ci.Get_Connected() == false)
    cout << "Связь с ФР разорвана";
```
### <a name="Error">Как получить описание ошибки, которую вернул ФР</a>
Код ошибки возвращается вызванным методом, а также его содержит свойство [ResultCode](Properties#group___properties_1gaa80cbc9da382cd9be76d05f400556cf5).  
Описании ошибки, произошедшей в последнем вызванном методе, содержит свойство [ResultCodeDescription](Properties#group___properties_1ga21bb38376b6409821ac21acdc1e7a311).
```C++
classic_interface ci;
int ret = ci.Beep();
if (ret != 0){
    std::string errDesc = ci.Get_ResultCodeDescription();
    cout << "Ошибка:" << ret << ":" << errDesc;
}
```
### <a name="Mode">Как узнать состояние ФР</a>
Короткий и полный запросы состояния можно узнать с помощью методов [GetShortECRStatus](Methods#group___base_methods_1ga0ae84596264552b7ce95a10acecc8225) и [GetECRStatus](Methods#group___base_methods_1ga31aa02120c0f37c11cb49a130f8cbccc) соответственно, предварительно заполнив свойство [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) (пароль оператора).  
```C++
classic_interface ci;
ci.Set_Password(1);
int ret = ci.GetECRStatus();
if (ret == 0){
    int mode = ci.Get_ECRMode();
    cout << "Режим:" << mode;
}
```
### <a name="Sale">Как напечатать чек продажи</a>  
Если этот чек продажи - первый в смене, то нужно предварительно открыть смену методом [OpenSession](Methods#group___base_methods_1ga5131b3e335c894a1cfbc6e43e25467b4).
```C++
classic_interface ci;
ci.Set_Password(1);
int ret = ci.GetECRStatus();
if (ret != 0){
    cout << "Ошибка " << ret;
    return;
}
int mode = ci.Get_ECRMode();
if (mode == 4)
    ret = ci.OpenSession();
```
Для того, чтобы напечатать чек продажи в открытой смене, нужно использовать методы [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f) и [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), заполнив используемые ими свойства.
```C++
classic_interface ci;
ci.Set_Password(1);
ci.Set_Quantity(1); //задаем количество товара в единицах или кг
ci.Set_Price(3000); //задаем цену в копейках
ci.Set_Tax1(0); //задаем номера налогов
ci.Set_Tax2(0);
ci.Set_Tax3(0);
ci.Set_Tax4(0);
ci.Set_StringForPrinting("Булка"); //задаем название товара
int ret = ci.Sale();
if (ret != 0){
    cout << "Ошибка продажи" << ret;
    return;
}
ci.Set_Summ1(20000); //задаем сумму наличных
ci.Set_StringForPrinting("строка закрытия"); //задаем необязательную строку
ret = ci.CloseCheck();
if (ret != 0){
    cout << "Ошибка закрытия чека" << ret;
    return;
}
ci.WaitForPrinting(); //дожидаемся окончания печати чека
```
Вместо методов [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f) / [ReturnSale](Methods#group___base_methods_1ga45e2bebe8f9b98a46ce2e00654eb9419) можно использовать более современный метод [FnOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4), а для закрытия чека - методы  [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6), [FnCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b). [Пример](https://github.com/shtrih-m/fr_drv_ng_examples/blob/dcbc5e75ad27c670479c135a57dcd989dd31277e/classic_interface/main.cpp#L242).
### <a name="Report">Как напечатать отчет с гашением</a>
Метод [PrintReportWithCleaning](Methods#group___base_methods_1gaff1205a0c87d915ef16fc71eb517e8cb) снимает Z-отчет. Для успешного выполнения метода необходимо в свойстве [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1) указать пароль системного администратора. По умолчанию он - 30. На всякий случай, можно предварительно заполнить пароль системного администратора в свойстве [SysAdminPassword](Properties#group___properties_1gad42a337ed27635456e0329b2836ea2fa).
```C++
classic_interface ci;
ci.Set_SysAdminPassword(30);
ci.Set_Password(30);
int ret = ci.PrintReportWithCleaning();
if (ret != 0){
    cout << "Ошибка снятия отчета с гашением" << ret;
    return;
}
ci.WaitForPrinting(); //дожидаемся окончания печати отчета
```
Аналогично метод [PrintReportWithoutCleaning](Methods#group___base_methods_1gaa306f96fa4aa2de814c0aac58e30a951) снимает X-отчет.

### <a name="Income">Как сделать внесение/выплату на ФР</a>
Внесение и выплата денежных сумм в ФР делаются методами [CashIncome](Methods#group___base_methods_1gaba64200fc90b64fb648e68cb896b16d8) и [CashOutcome](Methods#group___base_methods_1gac7642930fa3edd9c110de355233631ef) соответственно.  
Предварительно нужно заполнить сумму внесения/выплаты (свойство [Summ1](Properties#group___properties_1ga3b78ea2fbea5d412d5a1b8e1c64f1d29)) и пароль оператора (свойство [Password](Properties#group___properties_1ga9f54fb61915a823ad4c60a3a5698baa1)).  
Внесение:
```C++
classic_interface ci;
ci.Set_Password(1);
ci.Set_Summ1(10000);
int ret = ci.CashIncome();
if (ret != 0){
    cout << "Ошибка внесения" << ret;
    return;
}
ret = ci.WaitForPrinting();
```
Выплата:
```C++
classic_interface ci;
ci.Set_Password(1);
ci.Set_Summ1(9999);
int ret = ci.CashOutcome();
if (ret != 0){
    cout << "Ошибка выплаты" << ret;
    return;
}
ret = ci.WaitForPrinting();
```
### <a name="WaitForPrint">В каком случае необходимо дожидаться окончания печати</a>
При выполнении ряда команд, ФР на некоторое время занят печатью.  
И если в этот момент ФР дать новую команду, то он вернет ошибку 80 "Идет печать результатов выполнения предыдущей команды".  
Для того, чтобы этого не произошло, необходимо дождаться окончания печати документа с помощью метода [WaitForPrinting](Methods#group___base_methods_1ga932a7701315c342a59dd7c065a3a9dbc).  
Это необходимо делать после команд закрытия чека [CloseCheck](Methods#group___base_methods_1ga766411b6ec3bfb6be20c26fcd48dd306), [CloseCheckEx](Methods#group___base_methods_1ga6f4ca677f977482f36bafbd1288891f6), [FnCloseCheckEx](Methods#group___base_methods_1ga8f0dab763204209edd8f164f9ef5493b), после печати отчетов [PrintReportWithCleaning](Methods#group___base_methods_1gaff1205a0c87d915ef16fc71eb517e8cb), [PrintReportWithoutCleaning](Methods#group___base_methods_1gaa306f96fa4aa2de814c0aac58e30a951), операций внесения/выплаты [CashIncome](Methods#group___base_methods_1gaba64200fc90b64fb648e68cb896b16d8), [CashOutcome](Methods#group___base_methods_1gac7642930fa3edd9c110de355233631ef).
  
Для команд открытия смены [OpenSession](Methods#group___base_methods_1ga5131b3e335c894a1cfbc6e43e25467b4), открытия чека [OpenCheck](Methods#group___base_methods_1ga9e42bf3304c2d0851258c305b8a6d817), продажи [Sale](Methods#group___base_methods_1ga224d999af97b43dbdb7073998c385d2f) или [FnOperation](Methods#group___base_methods_1ga213cfe07a2309cb0bfc00ca58f984ab4), печати строки [PrintString](Methods#group___base_methods_1ga0d640642449312dabb64a9387d69b062)/[PrintWideString](Methods#group___base_methods_1ga725eaca6dddeb76eb900288ddde19cb4)/[PrintStringWithFont](Methods#group___base_methods_1gac5e40ec05a7e39f02513805a6f7ca0e6) и др., подавать команду [WaitForPrinting](Methods#group___base_methods_1ga932a7701315c342a59dd7c065a3a9dbc) не нужно. После вызова OpenCheck касса все печатающие команды складывает в буфер, и печать начинается только после вызова CloseCheck.

### <a name="PrintString">Печать текстовых строк до, после и внутри чека</a>
По умолчанию перед чеком печатается так называемое "клише", внутри чека печатается по строке перед каждой операцией и перед закрытием чека, а после чека печатается т.н. рекламный текст.  
Текст клише и рекламного текста задается в Таблице4 (первые три поля для рекламного текста, 4-14 - для клише). Настройки их печати задаются в Таблице1 (см. [Как поменять значение в таблицах ФР](#EditTable)).  
  
Текст строки перед операцией и перед закрытием чека задается с помощью свойства [StringForPrinting](Properties#group___properties_1ga6464258ce5e87133cb41f79db27213b5). Если это значение пустое, то строка в чеке отсутствует.  
  
Если возникает необходимость напечатать дополнительные строки внутри чека или после него, то нужно применять методы печати строки [PrintString](Methods#group___base_methods_1ga0d640642449312dabb64a9387d69b062)/[PrintWideString](Methods#group___base_methods_1ga725eaca6dddeb76eb900288ddde19cb4)/[PrintStringWithFont](Methods#group___base_methods_1gac5e40ec05a7e39f02513805a6f7ca0e6).

### <a name="EditTable">Как поменять значение в таблицах ФР</a>
Для того, чтобы изменить значение в таблице ФР, нужно воспользоваться методом [WriteTable](Methods#group___base_methods_1ga83df009f846e41e399a47f4e2c843a97), предварительно заполнив свойства: 
- номер таблицы [TableNumber](Properties#group___properties_1gad68b86360e0bb5c873486657593dc0d2), 
- номер ряда таблицы [RowNumber](Properties#group___properties_1gac048d4ec406d94f795937f6c98cef123), 
- номер поля таблицы [FieldNumber](Properties#group___properties_1ga4cb689bda2268d0f61303793ed83d373), 
- новое значение поля.  
  
Значения у полей бывают строкового и целого типа, типы полей таблиц указаны в документации на ФР. Для строкового типа заполняется свойство [ValueOfFieldString](Properties#group___properties_1ga1fdc714fb8b2e2b9bcbb46693df3f0b7), а для целого - [ValueOfFieldInteger](Properties#group___properties_1ga05a9bf198ba74a0e9a073c6b1b98a950) соответственно.  
  
Пример. Установить значение "3" в 7-ое поле 1-го ряда Таблицы17
```C++
classic_interface ci;
ci.Set_TableNumber(17);
ci.Set_RowNumber(1);
ci.Set_FieldNumber(7);
ci.Set_ValueOfFieldInteger(3);
ci.WriteTable();
```
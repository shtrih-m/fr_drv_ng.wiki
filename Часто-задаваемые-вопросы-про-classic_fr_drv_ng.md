- [Как установить связь с ФР](#Connect)
- [Как разорвать связь с ФР](#Disconnect)
- [Как получить описание ошибки, которую вернул ФР](#Error)
- [Как узнать состояние ФР](#Mode)
- [Как напечатать чек продажи](#Sale)
- [Как напечатать отчет с гашением](#Report)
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
Код ошибки возвращается вызванным методом, а также его содержит свойство [ResultCode](ResultCode).  
Описании ошибки, произошедшей в последнем вызванном методе, содержит свойство [ResultCodeDescription](ResultCodeDescription).
```C++
classic_interface ci;
int ret = ci.Beep();
if (ret != 0){
    std::string errDesc = ci.Get_ResultCodeDescription();
    cout << "Ошибка:" << ret << ":" << errDesc;
}
```
### <a name="Mode">Как узнать состояние ФР</a>
Короткий и полный запросы состояния можно узнать с помощью методов [GetShortECRStatus](GetShortECRStatus) и [GetECRStatus](GetECRStatus) соответственно, предварительно заполнив свойство [Password](Password) (пароль оператора).  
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
Если этот чек продажи - первый в смене, то нужно предварительно открыть смену методом [OpenSession](OpenSession).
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
Для того, чтобы напечатать чек продажи в открытой смене, нужно использовать методы [Sale](Sale) и [CloseCheck](CloseCheck), заполнив используемые ими свойства.
```C++
classic_interface ci;
ci.Set_Password(1);
ci.Set_Quantity(1); //задаем количество товара в единицах или кг
ci.Set_Price(3000); //задаем цену в копейках
ci.Set_Tax1(0); //задаем налоги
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
### <a name="Report">Как напечатать отчет с гашением</a>
Метод [PrintReportWithCleaning](PrintReportWithCleaning) снимает Z-отчет. Предварительно необходимо заполнить пароль системного администратора в свойстве [SysAdminPassword](SysAdminPassword).
```C++
classic_interface ci;
ci.Set_SysAdminPassword(30);
int ret = ci.PrintReportWithCleaning();
if (ret != 0){
    cout << "Ошибка снятия отчета с гашением" << ret;
    return;
}
ci.WaitForPrinting(); //дожидаемся окончания печати отчета
```
### <a name="Income">Как сделать внесение/выплату на ФР</a>
Внесение и выплата денежных сумм в ФР делаются методами [CashIncome](CashIncome) и [CashOutcome](CashOutcome) соответственно.  
Предварительно нужно заполнить сумму внесения/выплаты (свойство [Summ1](Summ1)) и пароль оператора (свойство [Password](Password)).  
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
Для того, чтобы этого не произошло, необходимо дождаться окончания печати документа с помощью метода [WaitForPrinting](WaitForPrinting).  
Это необходимо делать после команд закрытия чека [CloseCheck](CloseCheck), [CloseCheckEx](CloseCheck), [FnCloseCheckEx](FnCloseCheckEx), после печати отчетов [PrintReportWithCleaning](PrintReportWithCleaning), [PrintReportWithoutCleaning](PrintReportWithoutCleaning), операций внесения/выплаты [CashIncome](CashIncome), [CashOutcome](CashOutcome).
  
Для команд открытия смены [OpenSession](OpenSession), открытия чека [OpenCheck](OpenSession), продажи [Sale](Sale) или [FnOperation](FnOperation), печати строки [PrintString](PrintString)/[PrintWideString](PrintWideString)/[PrintStringWithFont](PrintStringWithFont) и др., подавать команду [WaitForPrinting](WaitForPrinting) не нужно. После вызова OpenCheck касса все печатающие команды складывает в буфер, и печать начинается только после вызова CloseCheck.

### <a name="PrintString">Печать текстовых строк до, после и внутри чека</a>
По умолчанию перед чеком печатается так называемое "клише", внутри чека печатается по строке перед каждой операцией и перед закрытием чека, а после чека печатается т.н. рекламный текст.  
Текст клише и рекламного текста задается в Таблице4 (первые три поля для рекламного текста, 4-14 - для клише). Настройки их печати задаются в Таблице1 (см. [Как поменять значение в таблицах ФР](#EditTable)).  
  
Текст строки перед операцией и перед закрытием чека задается с помощью свойства [StringForPrinting](StringForPrinting). Если это значение пустое, то строка в чеке отсутствует.  
  
Если возникает необходимость напечатать дополнительные строки внутри чека или после него, то нужно применять методы печати строки [PrintString](PrintString)/[PrintWideString](PrintWideString)/[PrintStringWithFont](PrintStringWithFont).

### <a name="EditTable">Как поменять значение в таблицах ФР</a>
Для того, чтобы изменить значение в таблице ФР, нужно воспользоваться методом [WriteTable](WriteTable), предварительно заполнив свойства: 
- номер таблицы [TableNumber](TableNumber), 
- номер ряда таблицы [RowNumber](RowNumber), 
- номер поля таблицы [FieldNumber](FieldNumber), 
- новое значение поля.  
  
Значения у полей бывают строкового и целого типа, типы полей таблиц указано в документации на ФР. Для строкового типа заполняется свойство [ValueOfFieldString](ValueOfFieldString), а для целого - [ValueOfFieldInteger](ValueOfFieldInteger) соответственно.  
  
Пример. Установить значение "3" в 7-ое поле 1-го ряда Таблицы17
```C++
classic_interface ci;
ci.Set_TableNumber(17);
ci.Set_RowNumber(1);
ci.Set_FieldNumber(7);
ci.Set_ValueOfFieldInteger(3);
ci.WriteTable();
```
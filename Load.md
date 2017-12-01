## Загрузка товаров
Загрузка товаров осуществляется в формате JSON следующего вида:

```json
[{
  "RetailPrice":"1500.00",
  "BarCode":"200100000001.00",
  "TradeTech":null,
  "ProducerFullName":"Betafarma",
  "DrugsFullName":"ХАЙР ВИТАЛ шампунь против выпаден 200мл",
  "SupplierFullName":"Протек",
  "MNN":null,
  "Ost":"0",
  "UnitFullName":"штука",
  "ProducerShortName":"Betafarma",
  "DrugsShortName":"ХАЙР ВИТ. шамп. 200мл против вып",
  "Packaging":null,
  "ID":"1",
  "UnitShortName":"шт."
}]
```

Данный файл можно получить из программы м-аптека+ с помощью [PhrExp](https://github.com/anatse/prhexp)

## Процесс загрузки
Страница выглядит следующим образом, процесс прост выбираем файл нажимаем "Загрузить"
В результатах загрузки будут записаны результаты

 ![](https://github.com/anatse/rph/blob/master/docs/images/load.png)


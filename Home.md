#  API автовывода метаDone.


## Авторизация
Для авторизации вы должны вставить свой апи ключ в хедер "Authorization"
```json
{    
    "Authorization": "Bearer 4f7d30e3-3773-4d3b-b06f-653ec48e469c"
}
```
## Запуск автовывода (1)
Для запуска автовывода вы должны сделать post запрос на `/openapi/withdraw/start`  
  
Request: no params  
  
Response:
```json
{
    "message": "Кошельки успешно поставлены на автовывод!",
    "dropped": ["address1 privateKey1", "address2 privateKey2"]
}
```

## Остановка автовывода (2)
Для остановки автовывода вы должны сделать post запрос на `/openapi/withdraw/stop`  
  
Request: no params  
  
Response:
```json
{
    "message": "Кошельки сняты с автовывода!"
}
```
## Получение состояния автовывода (3)
Чтобы узнать состояние автовывода, вы должны сделать post запрос на `/openapi/withdraw/status`  
  
Request: no params  
  
Response:
```json
{
    "active": true
}
```
## Получение кошельков с автовывода (4)
Чтобы получить кошельки с автовывода, вы должны сделать post запрос на `/openapi/withdraw/getwallets` 
  
Request: no params  
   
Response:
```json
{
    "wallets": ["address1 privateKey1", "address2 privateKey2"]
}
```
## Добавление кошельков в автовывод  (5)
_Для того чтобы добавить кошельки вам нужно:_  
_1) Выключить автовывод (2)_  
_2) Добавить кошельки (5)_  
_3) Включить автовывод (1)_
  
  
Чтобы добавить кошельки в автовывод, вы должны сделать post запрос на `/openapi/withdraw/addWallets`  
  
Request:
```json
{
    "wallets": ["address1 privateKey1", "address2 privateKey2"]
}
```
Response:
```json
{
    "message": "Кошельки успешно добавлены"
}
```
## Замена кошельков в автовыводе (6)
_Для того чтобы заменить кошельки вам нужно:_  
_1) Выключить автовывод (2)_  
_2) Заменить кошельки (6)_  
_3) Запустить автовывод (1)_
  
Чтобы заменить кошельки в автовыводе, вы должны сделать post запрос на `/openapi/withdraw/replacewallets`  
  
Request: 
```json
{
    "wallets": ["address1 privateKey1", "address2 privateKey2"]
}
```
Response:
```json
{
    "message": "Кошельки успешно заменены"
}
```
  
_Примечание:_ При замене кошельков, все старые кошельки удаляются.  
То есть, с помощью замены кошельков _(заменить на пустой массив)_ можно удалить все кошельки. 
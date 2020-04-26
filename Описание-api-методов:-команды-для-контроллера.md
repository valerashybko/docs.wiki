## Получить список команд

### http://sofiot-light.val/api/commandlist  

ответ:
```json
[
  {
    "commandTypeID":5,
    "command":"DIMDN",
    "level":null,
    "comment":"Освещение на 10 шагов меньше",
    "actual":true
  },
  {
    "commandTypeID":4,
    "command":"DIMUP",
    "level":null,
    "comment":"Освещение на 10 шагов больше",
    "actual":true
  },
  {"commandTypeID":7,"command":"GOMAX","level":100,"comment":"Максимальное освещение","actual":true},
  {"commandTypeID":6,"command":"GOMIN","level":5,"comment":"Минимальное освещение","actual":true},
  {"commandTypeID":9,"command":"GOOFF","level":0,"comment":"Выключить светильник","actual":true},
  {"commandTypeID":8,"command":"GOON","level":null,"comment":"Включить светильник","actual":true},
  {"commandTypeID":10,"command":"GOSC1","level":10,"comment":"Уровень освещения 1","actual":true},
  {"commandTypeID":11,"command":"GOSC2","level":30,"comment":"Уровень освещения 2","actual":true},
  {"commandTypeID":12,"command":"GOSC3","level":50,"comment":"Уровень освещения 3","actual":true},
  {"commandTypeID":13,"command":"GOSC4","level":70,"comment":"Уровень освещения 4","actual":true},
  {"commandTypeID":14,"command":"GOSC5","level":90,"comment":"Уровень освещения 5","actual":true},
  {"commandTypeID":1,"command":"NOCMD","level":null,"comment":"Нет команды","actual":true},
  {"commandTypeID":3,"command":"STPDN","level":null,"comment":"Освещение на шаг меньше","actual":true},
  {"commandTypeID":2,"command":"STPUP","level":null,"comment":"Освещение на шаг больше","actual":true}
]
```

## Поместить команду в очередь

### http://sofiot-light.val/api/queueUpCommand 

данные передаются POST-запросом

данные:
```json
{
  "ControllerId" : 9,
  "SerialNumber" : "fd00::212:4b00:17e3:e7ce",
  "Command" : "GOMIN"
} 
```

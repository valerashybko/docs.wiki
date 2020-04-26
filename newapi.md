Web Api

Для каждого типа сообщений используется свой адрес. Для каждой версии используется свой префикс в адресе ресурса.

Например:
http://light.sofiot.com/api/message/
http://light.sofiot.com/api-ver0012/message/
http://light.sofiot.com/api/processed/
http://light.sofiot.com/api-ver0011/processed/

Каждый обработчик запросов контроллера (граничного раутера) сохраняет текст запроса в виде json-строки в таблицу mesginputh (как и index.php).

Алгоритмы схожи, отличаются только форматы входящих и возвращаемых данных.

Processed

Формат немного отличается. Вместо объекта типа Dictionary, используется массив объектов:

{
"ControllerID": "9",
"Processed": [
{
"MessageID": "511",
"Result": {
"status": "Error",
"val": "lamps/fd00::212:4b00:1680:7c62/Cmd not found"
}
},
{
"MessageID": "512",
"Result": {
"status": "Error",
"val": "lamps/fd00::212:4b00:1680:7c62/Cmd not found"
}
}
]
}

Message

{
"ControllerID": "9",
"Message": [
{
"SN": "fd00::212:4b00:1bca:72a3",
"State": "80",
"LastDateTime": "2020-04-07T13:46:49",
"ArcPwr": "100",
"Tmp": 76,
"L": 500,
"P": "100",
"W": null,
"DT": null,
"RSSI": 122,
"TimeIsOut": false,
"IsAlive": true,
"GroupID": "0"
},
{
"SN": "fd00::212:4b00:1bca:72a3",
"State": "E4",
"LastDateTime": "2020-04-07T13:46:49",
"ArcPwr": "100",
"Tmp": 76,
"L": 500,
"P": "100",
"W": null,
"DT": null,
"RSSI": 122,
"TimeIsOut": false,
"IsAlive": true,
"GroupID": "0"
},
{
"SN": "fd00::212:4b00:1bca:7290",
"State": "B2",
"LastDateTime": "2020-04-07T13:46:49",
"ArcPwr": "50",
"Tmp": 76,
"L": 555,
"P": "50",
"W": null,
"DT": null,
"RSSI": -88,
"TimeIsOut": false,
"IsAlive": true,
"GroupID": "0"
}
]
}

Очередь команд/расписания

[{
"messageID" : 5101,
"message" : {
"method" : "POST",
"val" : "GOOFF",
"path" : "lamps/fd00::212:4b00:1680:7c62/Cmd"
}
},
{
"messageID" : 5102,
"message" : {
"method" : "POST",
"val" : "GOON",
"path" : "lamps/fd00::212:4b00:1680:7c62/Cmd"
}
}
},
. . .
]

Или 

[{
"messageID" : 5011,
"message" : {
"method" : "POST",
"val" : [
{"C":"GOSC4","T":"20:00"},
{"C":"GOOFF","T":"07:00"}
],
"path" : "lamps/fd00::212:4b00:1680:7c62/schs"
}
},
. . .
]



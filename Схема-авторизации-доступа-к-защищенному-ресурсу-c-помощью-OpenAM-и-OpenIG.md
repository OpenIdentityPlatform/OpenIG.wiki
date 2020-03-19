![Схема авторизации доступа к защищенному ресурсу c помощью OpenAM и OpenIG](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUg0KHRhdC10LzQsCDQsNCy0YLQvtGA0LjQt9Cw0YbQuNC4INC00L7RgdGC0YPQv9CwINC6IAAYBYnQuNGJ0LXQvdC90L7QvNGDINGA0LXRgdGD0YDRgdGDIGMg0L_QvtC80L7RidGM0Y4gT3BlbkFNINC4AAUFSUcK0JHRgNCw0YPQt9C10YAgLT4AEgc6AGcNINC6IEFQSSDQuNC70LggVUkgR0VUIC9hcHAKbm90ZSByaWdodCBvZgAzCrDRg9GC0LXQvdGC0YTQuNC6AIFGBtGPOiDQv9GA0L7QstC10YDQutCwINC90LDQu9C40YfQuNGPINGC0L7QugCBUgWwCgCBIQYgLT4gAIEcDjoAgWYF0LTQuAADBbrRggCBVAgAgRUFcGFzc3BvcnQvVUkvTG9naW4_Z290bz0AgS0FAIFdFkFNAIFhElVJAIE8DdC4AIE_DNC4AEkiAIILEkFNAIEzB7PQuACDTQWAAIIRCC8AghoaAIIBBUFNAIFxFQCCJAkAgQ0eAIMoQSDRgQCDDgy-0LwAgX8dAINgOLUAhWMI0LDQstC7AIVXBtGL0LkAgV0NsgCEKwbQtACBdAU_INC90LUg0L4AhDUFtwAZBb0gPwCFAhkAhlESAIURBtC-0LvRjNC3AIUYBbAAhToFu9GMINC40LzQtdC10YIAhgMRAIIUGD8KYWx0AIEPBwAoFgogICAAhn0HAIVJFACGbw600LvRjyDQtNCwAIdkB7PQvgCBGBiPINC-0LPRgAAnBbjRh9C10L0KZWxzZQBtHQCHMBYAiBYFgdGIAIZeB73QuNC1AIc4BwCHUAW70Y8gXG7QutC-0L0Ah0oG0YIAh2AIINC6ACMFggAaBbPQvgCHSw0g0LIAhS8MSldUL1MAggMQoACJQQo6IACEfgpcbgApBiBcbiBIVFRQIEhlYWRlcnMg0YEg0LjQvdGEAIo6BbwAijYHtdC5IACCFRnQtQCBaxMAaw7QnwCEEgWDAIJEBgCBfAYAhHIHAIgFDQCLLwawAIJ-GQA1NACKIwW7AIE9BgA7HACCHwwAhDkVvtGCAIprBYIAizgOCmVuZA&s=default)
```
title Схема авторизации доступа к защищенному ресурсу c помощью OpenAM и OpenIG
Браузер -> OpenIG: доступ к API или UI GET /app
note right of OpenIG: аутентфикация: проверка наличия токена
OpenIG -> Браузер: редирект OpenAM GET /passport/UI/Login?goto=/app
Браузер -> OpenAM: доступ к UI аутентификации GET /passport/UI/Login?goto=/app
note right of OpenAM: регистрация/аутентфикация
OpenAM -> Браузер: токен аутентификации 
Браузер -> OpenIG: доступ к API или UI GET /app с токеном аутентификации
note right of OpenIG: аутентфикация: предоставленный токен валиден ? не отозван ?
note right of OpenIG: авторизация: пользователь имеет доступ к  API или UI GET /app ?
alt не имеет доступ
    OpenIG -> Браузер: доступ для данного пользователя ограничен
else имеет доступ
    note right of OpenIG: расширение профиля \nконвертация кроткого токена в токен JWT/S
    OpenIG -> Ресурс:  GET /app \n JWT/S \n HTTP Headers с информацией о пользователе
    note right of Ресурс: Получение идентификатора пользователя
    note right of Ресурс: Получение ролей пользователя
    Ресурс -> Браузер: ответ API или UI
end
```
1) Так как авторизация выполняется через единый сервер авторизации, для получения токена необходимо обращаться к нему. Следующим HTTP запросом. 


```
POST /auth/realms/countries/protocol/openid-connect/token HTTP/1.1
Host: localhost:8484
Content-Type: application/x-www-form-urlencoded
Content-Length: 74

grant_type=password&client_id=countries_client&username=slavko&password=13
```

![](https://user-images.githubusercontent.com/48677713/132132087-52952f4a-4f6a-4e03-89f9-d0f5f0963ffe.png)
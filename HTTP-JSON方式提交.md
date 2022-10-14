一部分 [NXcloud](https://www.nxcloud.com) 的接口是以这种方式提交的。

* 需要设置 HTTP METHOD 为 `POST`
``` 
    HttpURLConnection connection = (HttpURLConnection) url.openConnection();
    connection.setRequestMethod("POST");
```

* 需要添加 `Content-Type: application/json`
```
    connection.setRequestProperty("Content-Type", "application/json; charset=UTF-8");
```
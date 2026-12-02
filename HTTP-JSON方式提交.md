# HTTP JSON Request Example

Some [NXcloud](https://www.nxcloud.com) APIs accept requests in this format.

- Set the HTTP method to `POST`:

```
    HttpURLConnection connection = (HttpURLConnection) url.openConnection();
    connection.setRequestMethod("POST");
```

- Add the `Content-Type: application/json` header:

```
    connection.setRequestProperty("Content-Type", "application/json; charset=UTF-8");
```

# HTTP Form Request Example

Most [NXcloud](https://www.nxcloud.com) APIs accept requests in this format.

- Set the HTTP method to `POST`:

```
    HttpURLConnection connection = (HttpURLConnection) url.openConnection();
    connection.setRequestMethod("POST");
```

- Add `Content-Type: application/x-www-form-urlencoded`:

```
    connection.setRequestProperty("Content-Type", "application/x-www-form-urlencoded; charset=UTF-8");
```

- URL-encode the submitted fields correctly:

```
    String body = "phone=8411111111&content=" + URLEncoder.encode("Your SMS content, your short-link content", "UTF-8") + "&.....";
```

Example of a request submitted using Postman:

![Postman request example](/images/http-form.png)

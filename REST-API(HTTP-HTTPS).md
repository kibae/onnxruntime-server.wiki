<!-- TOC -->

| HTTP method | HTTP path                       | Description     |
|-------------|---------------------------------|-----------------|
| **GET**     | /health                         | Health check    |
| **GET**     | /api/sessions                   | List sessions   |
| **POST**    | /api/sessions                   | Create sessions |
| **GET**     | /api/sessions/{model}/{version} | Get session     |
| **POST**    | /api/sessions/{model}/{version} | Execute session |
| **DELETE**  | /api/sessions/{model}/{version} | Destroy session |

- API documentation (Swagger) is built in. If you want the server to serve swagger, add the `--swagger-url-path=/swagger/` option at launch. This must be used with the `--http-port` or `--https-port` option.
  ```shell
  ./onnxruntime_server --http-port=8080 --swagger-url-path=/api-docs/
  ```
  - After running the server as above, you will be able to access the Swagger UI available at `http://localhost:8080/api-docs/`.
- [Swagger Sample](https://kibae.github.io/onnxruntime-server/swagger/)

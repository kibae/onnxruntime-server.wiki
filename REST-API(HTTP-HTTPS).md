
<!-- TOC -->

| HTTP method | HTTP path                                                                                                                       | Description     |
|-------------|---------------------------------------------------------------------------------------------------------------------------------|-----------------|
| **GET**     | [/api/sessions](https://kibae.github.io/onnxruntime-server/swagger/#/ONNX%20Runtime%20Session/listSessions)                     | List sessions   |
| **POST**    | [/api/sessions](https://kibae.github.io/onnxruntime-server/swagger/#/ONNX%20Runtime%20Session/createSession)                    | Create sessions |
| **GET**     | [/api/sessions/{model}/{version}](https://kibae.github.io/onnxruntime-server/swagger/#/ONNX%20Runtime%20Session/getSession)     | Get session     |
| **POST**    | [/api/sessions/{model}/{version}](https://kibae.github.io/onnxruntime-server/swagger/#/ONNX%20Runtime%20Session/executeSession) | Execute session |
| **DELETE**  | [/api/sessions/{model}/{version}](https://kibae.github.io/onnxruntime-server/swagger/#/ONNX%20Runtime%20Session/destroySession) | Destroy session |
| **GET**     | [/api/version](https://kibae.github.io/onnxruntime-server/swagger/#/ONNX%20Runtime/getONNXRuntimeVersion)                                             | Get ONNX Runtime version    |
| **GET**     | [/health](https://kibae.github.io/onnxruntime-server/swagger/#/Default/healthCheck)                                             | Health check    |

----

- API documentation (Swagger) is built in. If you want the server to serve swagger, add
  the `--swagger-url-path=/swagger/` option at launch. This must be used with the `--http-port` or `--https-port`
  option.
  ```shell
  ./onnxruntime_server --http-port=8080 --swagger-url-path=/api-docs/
  ```
    - After running the server as above, you will be able to access the Swagger UI available
      at `http://localhost:8080/api-docs/`.
- [Swagger Sample](https://kibae.github.io/onnxruntime-server/swagger/)

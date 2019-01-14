1. request resource
  * request custom header
    * lang: current language
    * appInfo: appVersion_deviceModel_deviceVersion
  * request json
    ```json
    {
      "id":"cached resId"
    }
    ```
  * response json
    ```json
    salt-dskllskjssd
    {
      "data":{
        "id":"cached resId",
        "api":{
          "api0":false,
          "api1":{}
        },
        "i18n":{},
        "style":{},
        "sql":{}
      }
    }
    ```
  * response error
    ```json
    salt-dskllskjssd
    {
      "error":[{
        "method":"applink",
        "message":"update app",
        "param":["https://playstore..."]
      }]
    }
    ```
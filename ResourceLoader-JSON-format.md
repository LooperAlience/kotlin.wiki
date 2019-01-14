1. request server resource list
  * request custom header
    * lang: current language
    * appInfo: appVersion_deviceModel_deviceVersion
  * response json
    ```json
    {
      "api":["resId", ],
      "i18n":["resId", ],
      "style":["resId", ],
      "sql":["resId", ]
    }
    ```
2. calculate uncached resources and request resource
  * request custom header
    * lang: current language
    * appInfo: appVersion_deviceModel_deviceVersion
  * request json
    ```json
    {
      "api":["resId", ],
      "i18n":["resId", ],
      "style":["resId", ],
      "sql":["resId", ]
    }
    ```
  * response json
    ```json
    {
      "api":{},
      "i18n":{},
      "style":{},
      "sql":{}
    }
    ```

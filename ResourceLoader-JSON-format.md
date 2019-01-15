1. resource 
  * request custom header
    * lang: current language
    * appInfo: appVersion_deviceModel_deviceVersion
  * request json
    ```json
    {
      "id":["cached resId"]
    }
    ```
  * response json
    ```json
    salt-dskllskjssd
    {
      "data":{
        "remove":["resId"],
        "resId":{
          "api":{
            "api0":{}
          },
          "i18n":{},
          "style":{},
          "sql":{},
          "ruleset":{}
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
2. local database
  * ch_res
    ```sql
    CREATE TABLE IF NOT EXISTS ch_res(
      res_rowid INTEGER PRIMARY KEY AUTOINCREMENT,
      id VARCHAR(255) NOT null,
      contents TEXT NOT null,
      UNIQUE(id)
    )
    ```
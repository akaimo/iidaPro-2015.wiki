DBやNSUserDefaultsに保存されている項目の一覧です。  

## Realm
### District
主に地域登録や登録地域のごみ分別に使います。  

| Column | Property types | Example |
|:-----|:-----|:-----|
| num | Int | 0 |
| area | String | 川崎区 |
| town | String | 浅田 |
| read | String | あさだ |
| read_head | String | あ |
| office | String | 南部 |
| normal_1 | String | 月 |
| normal_2 | String | 木 |
| bottle | String | 火 |
| plastic | String | 土 |
| mixedPaper | String | 金 |
| bigrefuse_date | String | 水 |
| bigRefuse_1 | Int | 2 |
| bigRefuse_2 | Int | 4 |

### TrashCategory
主にごみ分別検索に使います。  

| Column | Property types | Example |
|:-----|:-----|:-----|
| num | Int | 0 |
| title | String | アイロン |
| read | String | あいろん |
| read_head | String | あ |
| category | String | 普通ごみ |
| allCategory | String | 普通ごみ\|小物金属 |
| info | String | hogehoge |

### TipsObject
主に豆知識のデータとして使用します。  

| Column | Property types | Example |
|:-----|:-----|:-----|
| id | Int | 0 |
| title | String | ごみの水分を飛ばそう |
| detail | String | 生ゴミは、水分が... |
| genre | String | テクニック　|

## NSUserDefaults
### district
ユーザーが登録した地域の情報です。  
```
    district =     {
        area = "多摩区";
        "bigRefuse_1" = 1;
        "bigRefuse_2" = 3;
        "bigRefuse_date" = "月";
        bottle = "\U91d1";
        mixedPaper = "金";
        "normal_1" = "水";
        "normal_2" = "土";
        num = 234;
        office = "多摩";
        plastic = "火";
        read = "みた";
        "read_head" = "み";
        town = "三田";
    };
```

### defaultAlarm
デフォルトアラームのデータです。  
```
    defaultAlarm =     {
        bigRefuse =         {
            switch = off;
            time = "08:00";
        };
        bottle =         {
            switch = off;
            time = "08:00";
        };
        mixedPaper =         {
            switch = off;
            time = "08:00";
        };
        "normal_1" =         {
            switch = off;
            time = "08:00";
        };
        "normal_2" =         {
            switch = off;
            time = "08:00";
        };
        plastic =         {
            switch = off;
            time = "08:00";
        };
    };
```

### myAlarm
マイアラームの情報です。  
```
    myAlarm =     (
                {
            switch = off;
            time = "01/01 08:30";
            title = "\U30de\U30a4\U30a2\U30e9\U30fc\U30e0";
        }
    );
```

### firstRunData
初回起動の判断に使います。  
```
    firstRunDate = "2015-12-12 05:31:50 +0000";
```
DBやNSUserDefaultsに保存されている項目の一覧です。  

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
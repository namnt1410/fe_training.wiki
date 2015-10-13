# Study Log

-------------------------------------------

| カラム名    |     物理名   |      型      |    NULL     |   初期値 |  インデックス |
|:-----------|------------:|:------------:|:-----------:|:--------|:-------------|
| ID         |     ID    |     int     |NOT NULL||PK|
| ユーザーID     |      user_id |    varchar(30)    |NOT NULL||FK, index|
| 記述         |          log_data |     varchar(200)      |NOT NULL||
| タイム        |    created_at    |     datetime     |NOT NULL||index|
| タイム        |    updated_at    |     datetime     |NOT NULL|||

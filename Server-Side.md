# サーバー側の設計

## ルーティング
まず、terminal上で/TTRCapp/serverに移動し、サーバを起動する。
```
npm start
```
localhost:3000にアクセスすることでサーバーサイドが動く。

|method|URL|説明|
|:---:|:---|:---|
|GET|/|Expressにごあいさつ|
|POST|/test/post/api|テスト用。POSTされた内容をそのまま表示する。|
|POST|/user/register/api|新規ユーザ情報をPOST|
|POST|/user/login/api|ユーザ名とパスワードをPOSTして、ユーザ情報入手(ログイン時に使う)|
|POST|/user/delete/api|ユーザを削除(ユーザ退会)|
|GET|/user/list/api|ユーザを全取得|
|POST|/user/update/api|ユーザ情報を更新|
|POST|/recordgroup/register/api|レコードグループの追加|
|GET|/recordgroup/list/api|レコードグループの全取得|
|POST|/recorditem/register/api|レコードアイテムの追加|
|POST|/recorditem/list/api|レコードグループを指定して、対応する全てのレコードアイテムを取得|
|POST|/record/register/api|情報のPOST|
|POST|/record/delete/api|記録の削除|



---
---

## データベース設計

### rowingkuramae:User
登録したユーザの情報を管理する

|カラム名|型|属性|説明|
|:---|:---|:---|:---|
|user_id|INT|PRIMARY KEY, NOT NULL, UNIQUE, AUTO_INCREMENT|一意にユーザを決めるためのID。タプルを削除しても増えていく。|
|user_name|VARCHAR(20)|NOT NULL|ログイン時に使用する。アルファベット小文字のユーザ名。|
|hashed_pw|VARCHAR(45)|NOT NULL|ハッシュ化されたパスワード|
|mail|VARCHAR(50)|NOT NULL|メールアドレス。パスワード忘れた場合にメールを送る。ログインにも使える。|
|sex|VARCHAR(10)|NOT NULL|性別|
|auth|INT|NOT NULL, DEFAULT 0|権限(*表の下に詳細を記載)|
|birth_ymd|DATE||生年月日|
|k_lastname|VARCHAR(20)|NOT NULL|漢字表記の姓|
|k_firstname|VARCHAR(20)|NOT NULL|漢字表記の名|
|h_lastname|VARCHAR(20)||ひらがな表記の姓|
|h_firstname|VARCHAR(20)||ひらがな表記の名|
|is_active|INT|NOT NULL, DEFAULT 1|現役か否かのフラグ。記録の表示如何に関わる。|
|d_flg|INT|NOT NULL, DEFAULT 0|論理削除のフラグ。基本的にはこちらで削除を行う。|

*権限に入る値は以下の通り。
- 0:unauthorized 操作不可
- 1:admin 全ての管理が行える唯一の管理者
- 2:supporter サポーター。他人の記録を登録することができる。コックス、マネージャー、トレーナーがなることを推奨。設定から3になれる。
- 3:player 選手。自分の記録を行うことを主とする。人の記録を登録することはできないが、設定から2に変化できるので実質的な権限は2と同じ。(フロントの表示の差ということ)
- 4:viewer ビューア。監視用。記録を見たいOB方や外部コーチなどに見せるのに使える。

---

### rowingkuramae:RecordGroup
記録のグループを保持する。記録のグループとは、例えばエルゴ、ウェイト、体組成などの、グループである。RecordGroupと以下に記載するRecordItemで、一つの種目("エルゴ"の"2000m"など)を一意に決定する。

|カラム名|型|属性|説明|
|:---|:---:|:---|:---|
|group_id|INT|NOT NULL, PRIMARY KEY, AUTO_INCREMENT|一意に決定するためのID|
|group_name|VARCHAR(20)|NOT NULL|表示用のグループ名。エルゴやウェイトなど。|

### rowingkuramae:RecordItem
記録の種目を保持する。*種目とは、2000mやベンチプレスなどを指す。親となるRecordGroupを一つ持つ。

|カラム名|型|属性|説明|
|:---|:---:|:---|:---|
|item_id|INT|NOT NULL, PRIMARY KEY, AUTO_INCREMENT|一意に決定するためのID|
|item_name|VARCHAR(20)|NOT NULL|種目名|
|group_id|INT|NOT NULL, FOREIGN KEY|親となるRecordGroupのIDを持つ。|
|unit|||単位。記録の単位を入れる。"kg"や"s"などの文字列。|

*"エルゴ"の"2000m"と"ラン"の"2000m"は異なるタプルに入る。

### rowingkuramae:Record
毎回の記録を保持する。

|カラム名|型|属性|説明|
|:---|:---:|:---|:---|
|record_id|INT|NOT NULL, PRIMARY KEY, AUTO_INCREMENT|一意に決定するためのID|
|item_id|INT|NOT NULL, FOREIGN KEY|親となるRecordItemのIDを持つ。|
|player_id|INT|NOT NULL, FOREIGN KEY|メニュー等を行った選手のuser_id|
|registerer_id|INT|NOT NULL, FOREIGN KEY|記録を登録した者のuser_id。自分で登録すればplayer_idと一致するが、コックス等に登録してもらうときは一致しない。|
|result|VARCHAR(50)|NOT NULL|結果を入力する。エルゴなら"06:50,00"、ウェイトなら"50"などと入れる。|
|reps|INT|DEFAULT 1|回数|
|attr|JSON||「ダイナミックエルゴ」「マシン」などの属性を付与できる。後からグラフ化するときに、この属性が含まれているかで判別したりする。|

DB設計はもっと練る必要あり。
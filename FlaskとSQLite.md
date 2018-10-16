### SQLite

```bash
$ sqlite3 flask.sqlite
sqlite> create table user(id integer, name text, old integer, address text);
sqlite> insert into user values(1, 'Yamada', 19, 'Tokyo');
sqlite> insert into user values(2, 'Honda', 20, 'Nagoya');
sqlite> insert into user values(3, 'Lee', 23, 'Osaka');
sqlite> .exit
```

### インストールとディレクトリ構成 

```bash
$ sudo pip3 install jinja2
$ cd ./70_flask_sqlite_basic
$ tree
.
├── flask.sqlite
├── server.py
├── static
│   ├── index.css
│   └── index.js
└── templates
    └── index.html
```

### 実行

```bash
$ python3 ./server.py
```

### 確認

http://127.0.0.1:8080
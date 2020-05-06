Welcome to the compare-tables wiki!

## How to use

### Settings
```shell
cp env.yml.sample env.yml
```

#### Example `env.yml` 
```yml 
driver: mysql
host: localhost
port: 3306
username: root
password: ''
database: test
```
if you should compared double databases:
```yml
driver: mysql:postgres
host: localhost:localhost
port: 3306:5432
username: root:root
password: ':'
database: test:test_psql
not_same: true
```
or like this:
```yml
driver: mysql:postgres
host: localhost
port: 3306:5432
username: root
password: ''
database: test:test_psql
not_same: true
```
this mean, we can omitted same words.

### compare data
comming soon.
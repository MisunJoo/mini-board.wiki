```
CREATE TABLE user (
id bigint not null auto_increment,
user_name varchar(20),
password varchar(20),
primary key(id)
);
```

```
CREATE TABLE article (
id bigint not null auto_increment,
user_id bigint,
country varchar(10),
category varchar(10),
title varchar(10),
content text,
reg_date date,
primary key(id),
foreign key(user_id) references user(id)
);
```

```
CREATE REPLY()
```
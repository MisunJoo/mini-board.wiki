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
CREATE TABLE comment(
id bigint not null auto_increment,  -- 각 댓글의 id
article_id bigint,                  -- 어떤 article의 댓글인지를 나타내는 article의 id
user_id bigint,                     -- 댓글을 남긴 user의 id
content text,
reg_date date,
primary key(id),
foreign key(article_id) references article(id)
);
```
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
	user_name varchar(20),
	country varchar(10),
	category varchar(10),
	title varchar(50),
	content varchar(500),
	reg_date Date,
	primary key(id),
	foreign key(user_name) references user(user_name)
);
```

```
CREATE REPLY()
```
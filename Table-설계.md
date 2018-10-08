```
CREATE USER (
	id int not null, auto_increment,
	user_id varchar(20),
	password varchar(20),
	primary key(id)
);
```

```
CREATE ARTICLE (
	id int not null, auto_increment,
	user_id varchar(20),
	country varchar(10),
	category varchar(10),
	title varchar(50),
	content varchar(500),
	date Date,
	primary key(id),
	foreign key user_id references USER(user_id)
);
```

```
CREATE REPLY()
```
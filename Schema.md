
***
### **Users**

|Column Name|Data Type|Details
|---|---|---|
|id|integer|not null, primary key|
|username|string|not null, unique, indexed|
|email|string|not null, unique, indexed|
|password_digest|string|not null|
|session_token|string|not null, unique, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|


### **Photos**

|Column Name|Data Type|Details
|---|---|---|
|id|integer|not null, primary key|
|title|string|not null|
|description|text|not null|
|user_id|integer|not null, indexed, foreign key|
|album_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### **Albums**

|Column Name|Data Type|Details
|---|---|---|
|id|integer|not null, primary key|
|name|string|not null|
|description|text|not null|
|user_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### **Comments**

|Column Name|Data Type|Details
|---|---|---|
|id|integer|not null, primary key|
|body|text|not null|
|author_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### **Tags**

|Column Name|Data Type|Details
|---|---|---|
|id|integer|not null, primary key|
|name|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
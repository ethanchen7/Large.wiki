### **`users`**

| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| firstName   | varchar(50)    | not null |
| lastName    | varchar(50)    | not null |
| userName    | varchar(50)    | unique, not null |
| email       | email     | unique, not null |
| password    | password  | not null |
| bio         | varchar(255) |  |
| image       | image     |       |

### **`userTag`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| userId      | integer   | fk, references (user.id) |
| tagId       | integer   | fk, references (tag.id)      |

### **`tag`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| name         | varchar(255) | unique, not null |

### **`follow`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| followingId | integer   | fk, references (user.id) not null |
| followerId  | integer   | fk, references (user.id) not null |

### **`story`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| title          | varchar(50)   | not null |
| article          | text   | not null |
| tagId          | integer   | fk, references (tag.id) not null |
| userId | integer   | fk, references (user.id) not null |

### **`clap`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| storyId          | integer   | fk, references (story.id) not null |
| userId | integer   | fk, references (user.id) not null |

### **`comment`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| text          | varchar(255)   | not null |
| userId | integer   | fk, references (user.id) not null |
| storyId          | integer   | fk, references (story.id) not null |
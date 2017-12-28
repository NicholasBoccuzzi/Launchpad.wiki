# Users

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|email|string|not null, unique|
|username|string|not null, unique|
|session_token|string|not null, indexed, unique|
|password_digest|string|not null|
|location|string|not null|
|img_url|string|

# Projects

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|title|string|not null|
|currentFunding|integer|not null|
|goal|integer|not null|
|funded|boolean|default false, not null|
|categoryId|integer|not null|
|summary|string|not null|
|body|string|not null|
|creatorId|integer|not null|
|daysRemaining|integer|not null|

# Rewards

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|userId|integer|not null, foreign key|
|projectId|integer|not null, foreign key|
|body|string|not null|
|amount|integer|not null|

# Updates 

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|projectId|integer|not null, foreign key|
|body|string|not null|
|summary|string|not null|

# Category

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|name|string|not null|
|projectId|integer|not null, foreign key|

# Comments

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|projectId|integer|not null, foreign key|
|userId|integer|not null, foreign key|
|body|string|not null|



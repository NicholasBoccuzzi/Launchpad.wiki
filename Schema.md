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

**has many: projects, rewards, comments**

# Projects

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|title|string|not null|
|current_funding|integer|not null|
|funding_goal|integer|not null|
|funded|boolean|default false, not null|
|summary|string|not null|
|body|string|not null|
|creator_id|integer|not null|
|days_remaining|integer|not null|
|category | string | not null |
|subcategory | string |  |

**belongs to: user**

**has many: rewards, updates**
**belongs to: category, subcategory**


# Rewards

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|userId|integer|not null, foreign key|
|project_id|integer|not null, foreign key|
|estimated_delivery|string|not null|
|body|string|not null|
|amount|integer|not null|

**belongs to: user, project**


# Updates 

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|project_id|integer|not null, foreign key|
|body|string|not null|
|summary|string|not null|

**belongs to: project**

# Category

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|name|string|not null|

**has many: projects, subcategories**

# Subcategory

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|name|string|not null|
|category_id|integer|not null, foreign key|

**belongs to: category**

# Comments

| column name | data type | details |
| ------------- | ------------- | ------------- |
|id|integer|not null, primary key|
|project_id|integer|not null, foreign key|
|user_id|integer|not null, foreign key|
|body|string|not null|

**belongs to: user, project**



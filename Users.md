###User
- Able to input personal caffeine consumption and view personal data

###Data
| column          | type         |
|-----------------|--------------|
| id              | PK (int)     |
| first_name      | varchar(255) |
| last_name       | varchar(255) |
| email           | varchar(255) |
| hashed_password |              |

###Possibilities
- Ask for an optional age input on sign in
- If no age, try and infer based on first_name
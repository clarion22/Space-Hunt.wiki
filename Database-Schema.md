![SpaceHunt](https://user-images.githubusercontent.com/66930118/105775648-22ff6380-5f35-11eb-9384-91716aa6f8de.png)
## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, unique          |
| `email`           | string    | not null, unique          |
| `email`           | string    | not null, unique          |
| `name`            | string    | not null                  |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `hasMany` `Projects` association
- Sequelize `hasMany` `Discussions` association

## `Projects`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | string    | not null                       |
| `subheading`         | string    | not null                       |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `authorId` references `Users` table
- index on `authorId`
- Sequelize `belongsTo` `Users` association

## `Discussions`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `content`         | string    | not null                       |
| `userId `         | integer   | not null, foreign key          |
| `projectId `      | integer   | not null, foreign key          |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- `projectId` references `Projects` table
- Sequelize `belongsTo` `Users` association

## `Replies`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `parent_id`       | integer   | not null, foreign key          |
| `userId `         | integer   | not null, foreign key          |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- Sequelize `belongsTo` `Discussions` association
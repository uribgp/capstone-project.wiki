## User
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| email         | string      | not null                  |
| username      | string      | not null, indexed         |
| password      | string      | not null                  |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

user has_many rewards(through user_rewards)

## Project
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| owner_id      | integer     | not null                  |
| description   | string      | not null                  |
| organization  | string      |                  |
| location      | string      | not null                  |
| category_id   | integer     | not null                  |
| funding_goal  | integer     | not null, default(0)      |
| launch_date   | datetime    | not null                  |
| end_date      | datetime    | not null                  |
| total_pledges | integer     | default(0)                |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

project belongs_to users (foreignKey owner_id)

project belongs_to category (foreignKey category_id)

## Category
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| title         | string      | not null                  |

## Pledge
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| project_id    | integer     | not null                  |
| backer_id     | integer     | not null                  |
| reward_id     | integer     |                   |
| pledge_amt    | integer     | not null                  |
| funding_goal  | integer     | not null, default(0)      |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

pledge belongs_to user (foreignKey backer_id)

pledge belongs_to project (foreignKey project_id)



## Reward
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| project_id    | integer     | not null                  |
| min_donation  | integer     | not null                  |
| title         | string      | not null                  |
| picture       | string      | not null                  |
| description   | string      | not null                  |
|reward_id | int | |
| del_month     | string      | not null                  |
| del_year      | int         | not null                  |
| updated_at    | datetime    | not null                  |

reward belongs_to project (foreignKey project_id)

reward has_many user (through user_reward)


## User_reward
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| project_id    | integer     | not null                  |
| user_id       | integer     | not null                  |

user_reward belongs_to project (foreignKey project_id)

user_reward belongs_to user (foreignKey user_id)
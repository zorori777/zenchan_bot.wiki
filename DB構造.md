### 2018/06/09

# User

| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| nickname       | string        | ○         | 　○
| image       | text        | ○         | 　


# Plan
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| name       | string        | ○         | 　|
| executed_status       | enum        | ○         | 　|
| appointed_place       | string        |          | 　|
| appointed_at       | datetime        |          | 　|
| executed_at       | datetime        |          | 　|
| user_id       | integer        | ○      | 　|

**index**

- name

- executed_at

# ToDo
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| name       | string        | ○         | 　|
| image       | text        |          | 　|
| url       | text        |          | 　|
| caution       | string        |          | 　|
| eager_status      | enum        |       ○   | 　|
| user_id       | integer        | ○      | 　|

**index**

- name

- eager_status


# PlanTodo
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| plan_id       | integer        | ○         | 　|
| todo_id       | integer        | ○      | 　|

# Image
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| image       | text        | ○         | 　|
| image_type       | string        | ○      | 　|

# PlanComment
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| impressions       | text        | ○         | 　|
| image       | text        |       | 　|
| impressional_status       | enum        |       | 　|
| user_id       | integer        | ○      | 　|

# PlanCommentImage
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| plan_comment_id       | integer        | ○         | 　|
| image_id       | integer        | ○      | 　|

# Diary
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| name       | string        |       | 　|
| contents       | text        | ○         | 　|
| image       | text        |       | 　|
| user_id       | integer        | ○      | 　|

**index**

- name

# DiaryComment
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| impressions       | text        | ○         | 　|
| user_id       | integer        | ○      | 　|


# DiaryImage 
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| diary_id       | integer        | ○         | 　|
| image_id       | integer        | ○      | 　|

# Tag

## 2018/06/10 追記
# Like
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| user_id       | integer      | ○      | 　|
| diary_id       | integer        | ○         | 　|

### 2018/06/09

# User

| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| nickname       | string        | ○         | 　○
| image       | text        | ○         | 　


# Plan
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| title       | string        | ○         | 　|
| executed_status       | enum        | ○         | 　|
| appointed_place       | string        |          | 　|
| appointed_at       | datetime        |          | 　|
| executed_at       | datetime        |          | 　|
| user_id       | integer        | ○      | 　|

**index**

- title

- executed_at

# ToDo
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| title       | string        | ○         | 　|
| image       | text        |          | 　|
| url       | text        |          | 　|
| caution       | string        |          | 　|
| eager_status      | enum        |       ○   | 　|
| user_id       | integer        | ○      | 　|

**index**

- title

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
| title       | string        |       | 　|
| contents       | text        | ○         | 　|
| image       | text        |       | 　|
| user_id       | integer        | ○      | 　|

**index**

- title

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

# User

| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| nickname       | string        | ○         | 　○
| image       | text        | ○         | 　


# Plan
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| title       | string        | ○         | 　|
| executed_status       | enum        | ○         | 　|
| appointed_place       | string        |          | 　|
| appointed_at       | datetime        |          | 　|
| executed_at       | datetime        |          | 　|
| user_id       | references        | ○      | 　|

**index**

- title

- executed_at

# ToDo
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| title       | string        | ○         | 　|
| image       | text        |          | 　|
| url       | text        |          | 　|
| caution       | string        |          | 　|
| eager_status      | enum        |       ○   | 　|
| executed_status       | enum        | ○         | 　|
| user_id       | references        | ○      | 　|

**index**

- title

- eager_status


# PlanTodo
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| plan_id       | references        | ○         | 　|
| todo_id       | references        | ○      | 　|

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

# Diary
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| title       | string        |       | 　|
| contents       | text        | ○         | 　|
| image       | text        |       | 　|
| user_id       | references        | ○      | 　|

**index**

- title

# DiaryComment
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| impressions       | text        | ○         | 　|
| user_id       | integer        | ○      | 　|
| diary_id       | integer        | ○      | 　|

~~# DiaryLike~~
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| user_id       | references      | ○      | 　|
| diary_id       | references        | ○         | 　|

~~# TodoLike~~
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| user_id       | references      | ○      | 　|
| todo_id       | references        | ○         | 　|

# TodoComment
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| impressions       | text        | ○         | 　|
| image       | text        |       | 　|
| todo_id       | integer        |       | 　|
| user_id       | integer        | ○      | 　|

# TodoTag

| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
|  title      | string        | ○         | 　|
|  user_id      | integer        | ○         | 　|
|  todo_id      | integer        | ○      | 　|

## 2018/06/11 追記

# Like
| column | type | null | uniq |
|:-----------|------------:|------------:|------------|
| likeable_type       | string      | ○      | 　|
| likeable_id       | integer        | ○         | 　|

**todo と diaryのlike機能をpolimophicにて作成**
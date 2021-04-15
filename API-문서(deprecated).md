PostMan Document로 대체되었습니다.

---

# URL
Method | URL | Feat
-- | -- | --
GET | /tasks| List all tasks
POST | /tasks| Create a new task
GET | /tasks/:id | Get a task
PUT | /tasks/:id | Update a task
GET | /tasks/:type| List all tasks by type
DELETE | /tasks/:id | Delete a task and its items
PATCH | /tasks/:id/:targetId | Move a task to target

### List all tasks

**URL**
```
GET /tasks
```

**Request**
```
{}
```

**Response**
```
200 : OK
 {
        "id": 1,
        "title": "title1",
        "content": "content1",
        "writer": "writer1",
        "deleted": false,
        "previousId": 2
 },
```

### List all tasks by type

**URL**
```
GET /tasks/:type
```

**Request**
```
{}
```

**Response**
```
200 : OK
{
    "id": 1,
    "title": "title1",
    "content": "content1",
    "writer": "writer1",
    "deleted": false,
    "previousId": 2
}
```

### Create a new task

**URL**
```
POST /tasks
```

**Request**
```
{
    "title": "helloworld",
    "content":"programming with ESFJ team",
    "writer": "ESFJ"
}
```

**Response**
```
201 : Created
{1} //id 
```

### Get a task

**URL**
```
GET /tasks/:id
```

**Request**
```
{}
```

**Response**
```
200 : OK
{
    "id": 1,
    "title": "title1",
    "content": "content1",
    "writer": "writer1",
    "deleted": false,
    "previousId": 2
}
```

### Update a task

**URL**
```
PUT /tasks/:id
```

**Request**
```
{
    "title": "helloworld",
    "content":"programming with ESFJ team",
    "writer": "ESFJ"
}
```

**Response**
```
204: No Content
{}
```

### Delete a task and its items

**URL**
```
DELETE /tasks/:id
```

**Request**
```
1
```

**Response**
```
204: No Content
{}
```

### Move a task to target

**URL**
```
PATCH /tasks/:id/:targetId
```

**Request**
```
{}
```

**Response**
```
200 : OK
{

}
```
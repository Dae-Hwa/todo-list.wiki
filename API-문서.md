# URL
Method | URL | Feat
-- | -- | --
GET | /tasks| List all tasks
GET | /tasks/:type| List all tasks by type
POST | /tasks| Create a new task
GET | /tasks/:id | Get a task
PUT | /tasks/:id | Update a task
DELETE | /tasks/:id | Delete a task and its items
PATCH | /tasks/:id/:targetId | Move a task to target

### 시나리오1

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

### 시나리오2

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

 },
```

### 시나리오3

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
1 //id 
```

### 시나리오4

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

### 시나리오5

**URL**
```
POST /tasks/:id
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

### 시나리오6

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

### 시나리오7

**URL**
```
DELETE /tasks/:id/:targetId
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
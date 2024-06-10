## RRI Endpoint documentation

### 1. Endpoint: Get Layers
----
**URL:** `/api/layer`

**Method:** `GET`

**Description:**  
Fetches the three layers of the RRI framework.

---

**Request:**

**Headers:**
| Key           | Value               | Description                                   |
|---------------|---------------------|-----------------------------------------------|
| Authorization | `Not required` | (Note required) Bearer token for auth              |  
| Content-Type  | `application/json` (Optional)| Specifies the request content type   |


---

**Response:**

**Response Codes:**
| Code | Description                 |
|------|-----------------------------|
| 200  | OK - Request succeeded      |
| 404  | Not Found - User not found  |
| 500  | Internal server error       |

**Response Body:**
```json
{
    "layers": [
        {
            "id": 1,
            "name": "LAYER 1",
            "value": 1
        },
        
    ]
}
```

---

**Example:**

**Request Example:**

```bash
curl -X GET https://rri-backend.mosipcmuafrica.me/api/layer 
```

**Response Example:**

```json
{
    "layers": [
        {
            "id": 1,
            "name": "LAYER 1",
            "value": 1
        },
        {
            "id": 2,
            "name": "LAYER 2",
            "value": 2
        },
        {
            "id": 3,
            "name": "LAYER 3",
            "value": 3
        }
    ]
}
```


### 2. Endpoint: Get all questions
----
**URL:** `/api/questions`

**Method:** ` GET`

**Description:**  
An endpoint to get all questions.

---

**Request:**

**Headers:**
| Key           | Value          | Description                                       |
|---------------|----------------|---------------------------------------------------|
| Content-Type  | `application/json` (Optional) | Specifies the request content type |

**Query Parameters:**
| Parameter | Type   | Required | Description                                   |
|-----------|--------|----------|-----------------------------------------------|
| id        | string | (Optional)| ID of the layer to get a list of questions   |


**Response:**

**Response Codes:**
| Code | Description                    |
|------|--------------------------------|
| 200  | OK - Request succeeded         |
| 404  | Not Found - Resource not found |
| 500  | Internal Server Error          |

**Response Body:**
```json
{
    "questions": [
        {
            "id": 5,
            "number": 13,
            "question": "The question title",
            "layerId": 3,
            "subquestions": [
                {
                    "id": 6,
                    "questionText": "The question",
                    "type": "choice",
                    "weight": 10,
                    "questionId": 5
                }
            ]
        },
]
}
```
---

**Example:**

**Request Example:**

```bash
curl -X GET https://rri-backend.mosipcmuafrica.me/api/questions?d=3

```

**Response Example:**

```json
{
    "questions": [
        {
            "id": 5,
            "number": 13,
            "question": "How do you ensure that individuals and communities have How ....",
            "layerId": 3,
            "subquestions": [
                {
                    "id": 6,
                    "questionText": "You ensure that individuals and communities have ....",
                    "type": "choice",
                    "weight": 10,
                    "questionId": 5
                }
            ]
        },
        {
            "id": 6,
            "number": 14,
            "question": "How do you ensure that human values and ethical considerations ...",
            "layerId": 3,
            "subquestions": [
                {
                    "id": 7,
                    "questionText": "You ensure that human values and ethical considerations ....",
                    "type": "choice",
                    "weight": 10,
                    "questionId": 6
                }
            ]
        }
    ]
}
```

### 3. Endpoint: Create a project
----
**URL:** `/api/project`

**Method:** `POST`

**Description:**  
An endpoint to create a project Ex: Open Data Portal.

---

**Request:**

**Headers:**
| Key           | Value          | Description                            |
|---------------|----------------|----------------------------------------|
| Authorization | `token` | (Required) Token for auth       |
| Content-Type  | `application/json` | (Required) Specifies the request content type |


**Request Body:**
```json
{
   "projectName":"Open Data Portal"
}
```

---

**Response:**

**Response Codes:**
| Code | Description                    |
|------|--------------------------------|
| 200  | OK - Request succeeded         |
| 202  | Anonymous account created      |
| 401  | Unauthorized - Auth required   |
| 400  | Bad request                    |
| 404  | Not Found - Resource not found |
| 500  | Internal Server Error          |

**Response Body: (200)**
```json
{
    "message": "Project created.",
    "data": {
        "id": "number",
        "name": "project",
        "userId": "userId"
    }
}
```
**Response Body: (202)**
```json
{
    "message": "Account created. Please use the token provided for anonymous authentication.",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9....",
        "user": {
            "id": "number",
            "email": "email",
            "firstName": "Anonymous",
            "lastName": "last name",
            "privilege": "USER",
            "createdAt": "yyy-mm-ddThh:mm:ss.tsZ"
        }
    }
}
```
**Note: use the provided token to be able to create a  project if you do not have an account on the system**

---

**Example:**

**Request Example:**

```bash
curl -X POST https://rri-backend.mosipcmuafrica.me/api/project \
-H "Authorization: your_token " \
-H "Content-Type: application/json" \
-d '{
  "projectName": "Open Data Project",
}'
```

**Response Example:**

```json
{
    "message": "Project created.",
    "data": {
        "id": 7,
        "name": "Open Data Project",
        "userId": 5
    }
}
```
***NB: If the project already exist (The project with the exact name ) the system returns the project found in the DB***

```json
{
    "message": "Let's proceed with Open Data Project.",
    "data": {
        "id": 7,
        "name": "Open Data Project",
        "userId": 5,
        "evaluations": [
            {
                "id": 9,
                "projectId": 7,
                "score": [
                    0,
                    0,
                    0,
                    0
                ],
                "timeStarted": "2024-06-05T08:04:54.412Z",
                "lastUpdateTime": "2024-06-05T08:04:54.412Z",
                "layersDone": 0
            }
        ]
    }
}
```

### 4. Endpoint: Submit responses
----
**URL:** `/api/submit`

**Method:** `POST`

**Description:**  
An endpoint to submit responses.

---

**Request:**

**Headers:**
| Key           | Value          | Description                            |
|---------------|----------------|----------------------------------------|
| Authorization | `token` | (Required) Token for auth       |
| Content-Type  | `application/json` | (Required) Specifies the request content type |


**Request Body:**
```json
{
   "projectId": "projectId", 
   "answers": [
                 {
                   "id":"number",
                   "score":"number"
                 },
              ]
}
```

**Response:**

**Response Codes:**
| Code | Description                    |
|------|--------------------------------|
| 200  | OK - Request succeeded         |
| 202  | Anonymous account created      |
| 401  | Unauthorized - Auth required   |
| 400  | Bad request                    |
| 404  | Not Found - Resource not found |
| 500  | Internal Server Error          |

**Response Body: (200)**
```json
{
    "message": "Submitted successifully",
    "evaluation": {
        "id": 11,
        "projectId": 7,
        "score": [
            0,
            0,
            0,
            0
        ],
        "timeStarted": "yyyy-mm-ddThh:mm:ss.932Z",
        "lastUpdateTime": "yyyy-mm-ddThh:mm:ss.932Z",
        "layersDone": 1
    }
}
```
---

**Example:**

**Request Example:**

```bash
curl -X POST https://rri-backend.mosipcmuafrica.me/api/submit \
-H "Authorization: your_token " \
-H "Content-Type: application/json" \
-d '{
   "projectId": 7, 
   "answers": [
                 {
                   "id":1,
                   "score":2
                 },
{
                   "id":2,
                   "score":9
                 },
              ]
}'
```

**Response Example:**

```json
{
    "message": "Submitted successifully",
    "evaluation": {
        "id": 11,
        "projectId": 7,
        "score": [
            0,
            0,
            0,
            0
        ],
        "timeStarted": "2024-06-05T11:54:13.932Z",
        "lastUpdateTime": "2024-06-05T11:54:26.329Z",
        "layersDone": 1
    }
}
```

### 5. Endpoint: Get projects
----
**URL:** `/api/projects`

**Method:** `POST`

**Description:**  
An endpoint to get a the projects evaluation results.

---

**Request:**

**Headers:**
| Key           | Value          | Description                            |
|---------------|----------------|----------------------------------------|
| Authorization | `token` | (Required) Token for auth                     |

**Response:**

**Response Codes:**
| Code | Description                    |
|------|--------------------------------|
| 200  | OK - Request succeeded         |
| 401  | Unauthorized - Auth required   |
| 404  | Not Found - Resource not found |
| 500  | Internal Server Error          |

**Response Body: (200)**
```json
{
    "data": [
        {
            "id": "number",
            "name": "project name",
            "userId": "number",
            "evaluations": [
                {
                    "id": "number",
                    "projectId": "number",
                    "score": [
                        0,
                        0,
                        0,
                        0
                    ],
                    "timeStarted": "yyyy-mm-ddThh:mm:ss.tttZ",
                    "lastUpdateTime": "yyyy-mm-ddThh:mm:ss.tttZ",
                    "layersDone": "1 or 0"
                }
            ]
        },
        
            ]
        }
```
---

**Example:**

**Request Example:**

```bash
curl -X GET https://rri-backend.mosipcmuafrica.me/api/projects \
-H "Authorization: your_token " \
```

**Response Example:**

```json
{
    "data": [
        {
            "id": 6,
            "name": "Open Data",
            "userId": 5,
            "evaluations": [
                {
                    "id": 8,
                    "projectId": 6,
                    "score": [
                        0,
                        0,
                        0,
                        0
                    ],
                    "timeStarted": "2024-06-05T07:58:24.446Z",
                    "lastUpdateTime": "2024-06-10T08:19:02.797Z",
                    "layersDone": 0
                }
            ]
        },
        {
            "id": 7,
            "name": "Open Data Project",
            "userId": 5,
            "evaluations": [
                {
                    "id": 11,
                    "projectId": 7,
                    "score": [
                        0,
                        0,
                        0,
                        0
                    ],
                    "timeStarted": "2024-06-05T11:54:13.932Z",
                    "lastUpdateTime": "2024-06-05T11:54:26.329Z",
                    "layersDone": 1
                },
                {
                    "id": 9,
                    "projectId": 7,
                    "score": [
                        0,
                        0,
                        0,
                        0
                    ],
                    "timeStarted": "2024-06-05T08:04:54.412Z",
                    "lastUpdateTime": "2024-06-05T12:11:24.774Z",
                    "layersDone": 1
                },
                {
                    "id": 10,
                    "projectId": 7,
                    "score": [
                        0,
                        0,
                        0,
                        0
                    ],
                    "timeStarted": "2024-06-05T11:52:21.535Z",
                    "lastUpdateTime": "2024-06-10T08:19:02.946Z",
                    "layersDone": 1
                }
            ]
        }
    ]
}
```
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
| Key           | Value               | Description                         |
|---------------|---------------------|-------------------------------------|
| Authorization | `Not required` | (Note required) Bearer token for auth    |  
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


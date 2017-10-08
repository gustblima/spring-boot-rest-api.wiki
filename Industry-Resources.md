**List of Industries**
----
  Returns json data showing a list of industries.

| **Endpoint**  | **Method** |
| --------------|------------|
| /industries| `GET`|

<br>

| **Params**    |  **Description** | **Required** |
|---------------|------------------|------------- |
|`&page=integer`| Choose Page offset| No|
|`&size=integer`| Choose Page offset| No|

* **Success:**

  * **Code:** 200 <br>
    **Content:** ```json {
    "content": [ {
           "id": 1,
            "title": "Vehicles"
        }
    ],
    "totalPages": 1,
    "totalElements": 10,
    "last": true,
    "size": 20,
    "number": 0,
    "sort": null,
    "first": true,
    "numberOfElements": 1```

___

**List of Industry's Companies**
----
  Returns json data showing a list of companies from a industry.

| **Endpoint**  | **Method** |
| --------------|------------|
| /industries/:id/companies| `GET`|

<br>

| **Params**    |  **Description** | **Required** |
|---------------|------------------|------------- |
|`&id=integer`  | Industry Id       | Yes|
|`&page=integer`| Choose Page offset| No|
|`&size=integer`| Choose Page offset| No|

* **Success:**

  * **Code:** 200 <br>
    **Content:** ```json {
    "content": [ {
            "id": 1,
            "industryId": 1,
            "industry": "Vehicles",
            "name": "Retrovee",
            "cnpj": "41138784000104",
            "telephone": "202-555-0162",
            "website": "retrovee.com"
        },
    ],
    "totalPages": 1,
    "totalElements": 1,
    "last": true,
    "size": 20,
    "number": 0,
    "sort": null,
    "first": true,
    "numberOfElements": 1```

* **Error:**

  * **Code:** 400 <br>
    **Content:** ```json { status:400, message: "Industry not found for id 53"}``` 

  <br>
___
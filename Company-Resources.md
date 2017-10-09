**One Company**
----
  Returns json data showing one company.

| **Endpoint**  | **Method** |
| --------------|------------|
| /companies/:id | `GET`     |

<br>

| **Params**    |  **Description** | **Required** |
|---------------|------------------|------------- |
|`id=integer`   | Company Id      | Yes           |

* **Success:**

  * **Code:** 200
    **Content:** `{    "id": 1,
    "industryId": 1,
    "industry": "Vehicles",
    "name": "Retrovee",
    "cnpj": "41138784000104",
    "telephone": "202-555-0162",
    "website": "retrovee.com"
   }`

* **No Content:**
    * **Code:** 204
    **Content:** *blank*


___

**List of Companies**
----
  Returns json data showing a list of companies.

| **Endpoint**  | **Method** |
| --------------|------------|
| /companies| `GET`|

<br>

| **Params**    |  **Description** | **Required** |
|---------------|------------------|------------- |
|`&name=string` | Filter companies by `name` <br> that **contains** the specified value | No|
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
        }
    ],
    "totalPages": 1,
    "totalElements": 10,
    "last": true,
    "size": 20,
    "number": 0,
    "sort": null,
    "first": true,
    "numberOfElements": 10 ```

___



**Create Company**
----
  Register a new company
  Returns json data showing the id of the new company.

| **Endpoint**  | **Method** | **Consumes**|
| --------------|------------|-------------|
| /companies| `POST`|`application/json`|
<br>

| **Data Params**    |  **Description** | **Required** |
|--------------------|------------------|------------- |
|`name=string`       | Employee's Name  | Yes          |
|`gender=string`| Employee's Gender <br> (``male`` or ``female``)| Yes|
|`industryId=integer`| Company's Industry Id| Yes|
|`cnpj=string`| Only numbers, length = 14| Yes|
|`telephone=string`| Telephone | No |
|`website=string`| Website | No|

* **Success:**

  * **Code:** 201 <br>
    **Content:** ```json {
    id:1 } ```
    
* **Error:**

  * **Code:** 400 <br>
    **Content:** ```json { status:400, message: "Invalid CNPJ Value"}``` 

  <br>

  * **Code:** 409 <br>

    **Content:** ```json { status:409, message: "Duplicated Data Violation"}``` 
___

**List of Company's Employees**
----
  Returns json data showing a list of employees from a company.

| **Endpoint**  | **Method** |
| --------------|------------|
| /companies/:id/employees| `GET`|

<br>

| **Params**    |  **Description** | **Required** |
|---------------|------------------|------------- |
|`&id=integer`  | Company Id       | Yes|
|`&page=integer`| Choose Page offset| No|
|`&size=integer`| Choose Page offset| No|

* **Success:**

  * **Code:** 200 <br>
    **Content:** ```json {
    "content": [ {
            "id": 3,
            "name": "alisa laitinen",
            "gender": "female",
            "employerId": 2,
            "employer": "Demm",
            "email": "alisa.laitinen@example.com",
            "jobTitle": "Engineer",
            "seed": "d369034da2048aa1"
        },
    ],
    "totalPages": 1,
    "totalElements": 10,
    "last": true,
    "size": 20,
    "number": 0,
    "sort": null,
    "first": true,
    "numberOfElements": 10 ```

* **Error:**

  * **Code:** 400 <br>
    **Content:** ```json { status:400, message: "Company not found for id 53"}``` 

  <br>
___
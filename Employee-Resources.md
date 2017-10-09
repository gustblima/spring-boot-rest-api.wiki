**One Employee**
----
  Returns json data showing one employee.

| **Endpoint**  | **Method** |
| --------------|------------|
| /employees/:id | `GET`     |

<br>

| **Params**    |  **Description** | **Required** |
|---------------|------------------|------------- |
|`id=integer`   | Employee Id      | Yes           |

* **Success:**

  * **Code:** 200
    **Content:** `{ id : 1, name : "Jenny Hale", gender: "female", employerId : 3, employer:"Rastr", email : "jenny@random.com", cpf : "11111111111", jobTitle : "Developer", seed: '1315135135' }`

* **No Content:**
    * **Code:** 204
    **Content:** *blank*


___

**List of Employees**
----
  Returns json data showing a list of employees.

| **Endpoint**  | **Method** |
| --------------|------------|
| /employees| `GET`|

<br>

| **Params**    |  **Description** | **Required** |
|---------------|------------------|------------- |
|`&job=string`  | Filter employees <br> by Job Title that **contains** the specified value | No|
|`&page=integer`| Choose Page offset| No|
|`&size=integer`| Choose Page offset| No|

* **Success:**

  * **Code:** 200 <br>
    **Content:** ```json {
    "content": [{ 
            "id": 1,
            "name": "gabrielle park",
            "gender": "female",
            "employerId": 1,
            "employer": "Retrovee",
            "email": "gabrielle.park@example.com",
            "cpf": "11111111111",
            "jobTitle": "CEO",
            "seed": "748b50458d4835de"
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

___

**Create Employee**
----
  Register a new employee
  Returns json data showing the id of the new employee.

| **Endpoint**  | **Method** | **Consumes**|
| --------------|------------|-------------|
| /employees| `POST`|`application/json`|
<br>

| **Data Params**    |  **Description** | **Required** |
|--------------------|------------------|------------- |
|`name=string`       | Employee's Name  | Yes          |
|`gender=string`| Employee's Gender <br> (``male`` or ``female``)| Yes|
|`employerId=integer`| Company Id which <br> Employeer works | Yes|
|`email=string`| Employee's Name| Yes|
|`cpf=string`| Only numbers, length = 11| No|
|`jobTitle=string`| Employee's Job Title| No |
|`seed=string`| Number from RandomUser| No|

* **Success:**

  * **Code:** 201 <br>
    **Content:** ```json {
    id:1 } ```
    
* **Error:**

  * **Code:** 400 <br>
    **Content:** ```json { status:400, message: "Invalid CPF Value"}``` 

  <br>

  * **Code:** 409 <br>

    **Content:** ```json { status:409, message: "Duplicated Data Violation"}``` 
___
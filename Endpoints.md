Here are listed all REST Api endpoints of the backend application. You can interact with them using a simple HTTP client or a more complex client like Postman. There is a Postman export file which you could use to test this API. 

## Login Endpoints

### User Login

Checks the user information provided and return a valid JWT token

* **URL**

  /api/login

* **Method**

  `POST`

* **URL Params**

  None

* **Data Params**

  `{"username": "admin", "password": "password"}`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"token":
"JWT_TOKEN"}`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"message": "could not verify"}`

## Brand Endpoints
**Note:** All the brand endpoints, except for the list ones, are restricted to users with admin privilege
### Brand List

Lists all the brands with a pagination filter

* **URL**

  /api/brand

* **Method**

  `GET`

* **URL Params**

  `page={int}&row={int}`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"results": [{"id": "60b25c6b7bc3d45df498fc85", "name": ...}], "total": 5}`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"message": "could not verify"}`

### Brand Get

Lists the brand info based on the given id

* **URL**

  /api/brand/<_id>

* **Method**

  `GET`

* **URL Params**

  `<_id>` Identifier of the brand

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"results": {"id": "60b374d27bc3d46e8c886d80", "name": "Sony", ...}}`

* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{"message": "Invalid payload"}`

### Brand Creation

Creates a new brand with the given info

* **URL**

  /api/brand

* **Method**

  `POST`

* **URL Params**

  None

* **Data Params**

  `{"name":"Sony","country":"EEUU","year":2000,"ceo":"The CEO","entry":100000,"isin":"US0000000000"}`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"results": {"id": "60b25c6b7bc3d45df498fc85", "name": "Apple", ...}}`

* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{"message": "Invalid payload"}`

### Brand Update

Updates the information of the given Brand.
* **URL**

  /api/brand/<_id>

* **Method**

  `PUT`

* **URL Params**

  `<_id>` Identifier of the brand

* **Data Params**

  `{"name":"Sony","country":"EEUU","year":2000,"ceo":"The CEO","entry":100000,"isin":"US0000000000"}`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"results": {"id": "60b25c6b7bc3d45df498fc85", "name": "Apple", ...}}`

* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{"message": "Invalid payload"}`

### Brand Delete

Removes the document of the given Brand.

* **URL**

  /api/brand/<_id>

* **Method**

  `DELETE`

* **URL Params**

  `<_id>` Identifier of the brand

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"message": "deleted successfully"}`

* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{"message": "Invalid payload"}`

### Brands Delete

Removes the documents of the given Brands.

* **URL**

  /api/brand

* **Method**

  `DELETE`

* **URL Params**

  `ids={str},{str}...` Comma sepparated list of ids to delete

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"message": "deleted successfully"}`

* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{"message": "Invalid payload"}`

## Phone Endpoints

### Phone List

Lists all the phone records on the database with a pagination filter

* **URL**

  /api/phone

* **Method**

  `GET`

* **URL Params**

  `?page={int}&rows={int}`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"results": [{"id": "60b25c6b7bc3d45df498fc87", "name": ...}], "total": 13}`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"message": "could not verify"}`

### Phone Get

Lists the phone info based on the given id

* **URL**

  /api/phone/<_id>

* **Method**

  `GET`

* **URL Params**

  `<_id>` Identifier of the phone

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"results": {"id": "60b25c6b7bc3d45df498fc87", "name": "...}}`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"message": "Invalid payload"}`

### Phone Create

Creates a new Phone record on the database.

* **URL**

  /api/phone

* **Method**

  `POST`

* **URL Params**

  None

* **Data Params**

  `{"brand":{"id":"60b25c6b7bc3d45df498fc85"},"name":"iPhone 6S","so":"iOS 10","water_proof":false,"h5g":false,"ram":2}`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"results": {"id": "60b385857bc3d4623417a14a", "name": ...}`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"message": "Invalid payload"}`

### Phone Update

Updates the information of the phone

* **URL**

  /api/phone/<_id>

* **Method**

  `PUT`

* **URL Params**

  `<_id>` Identifier of the phone

* **Data Params**

  `{"brand":{"id":"60b25c6b7bc3d45df498fc85"},"name":"iPhone 6S","so":"iOS 10","water_proof":false,"h5g":false,"ram":2}`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"results": {"id": "60b385857bc3d4623417a14a", "name": ...}`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"message": "Invalid payload"}`

### Phone Deletion

Deletes the phone entry from the database

* **URL**

  /api/phone/<_id>

* **Method**

  `DELETE`

* **URL Params**

  `<_id>` Identifier of the phone

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{"message": "Deleted successfully"}`

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{"message": "Invalid payload"}`
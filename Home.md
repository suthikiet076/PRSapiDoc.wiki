# PRS API DOC
**Create Patient**
----
  Create patient object into database.

* **URL**

  /patient/v1/

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  {HN=0111&FirstName=suthikiet&LastName=vongna}

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `{ Created }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not Found" }`

  OR

  * **Code:** 409 Conflict <br />
    **Content:** `{ error : "exist HN !!!" }`

----
**Search Patient**
----
  Get Patient information.

* **URL**

  /patient/v1/:HN

* **Method**

  'GET'

* **URL Rarams**

  **Required:**

  `HN=[Integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ HN : 0091, FirstName : suthikiet, LastName : Vongna }`

* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Not Found" }`


  



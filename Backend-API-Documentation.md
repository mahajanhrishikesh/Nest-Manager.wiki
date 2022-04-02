Welcome to the SE-Project wiki!

**Register Applicant**
----
  <_Registers the applicant bio-data into the Applicants Database._>

* **URL**

  http://localhost:8080/register

* **Method:**
  
   `POST` 
  
*  **URL Params**

   <_None._>

* **Data Params**

   **Required:**
 
   `fname=[text]`
   `lname=[text]`
   `email=[text]`
   `dob=[text]`

   **Optional:**
 
   <_All parameters are compulsory!_>

* **Success Response:**
  
  <_No reaction programmed in as of now_>

  * **Code:** 200 <br />
    **Content:** `{ null }`

* **Sample Call:**

   Object { fname: "Sunny", lname: "Deol", email: "sunny.deol@gmail.com", dob: "2022-03-15" }

* **Notes:**

  <_Database is equipped to add one applicant only once however, the error for re-entering the used email ID is still present, need to rectify the same later on._> 

<hr>

**Get All Applicants**
----
  <_Fetches the list of all applicants who have applied to the position till now._>

* **URL**

  http://localhost:8080/getAllApplicants

* **Method:**
  
   `POST` 
  
*  **URL Params**

   <_None._>

* **Data Params**

   <_None._>

* **Success Response:**
  
  <_No reaction programmed in as of now_>

  * **Code:** 200 <br />
    **Content:** `0	
Fname	"gerg"
Lname	"gerg"
Email	"whrw@ber.com"
Dob	"2022-03-23"
1	
Fname	"Sus"
Lname	"Susperson"
Email	"sus.susperson@gmail.com"
Dob	"2022-03-24"
2	
Fname	"Sunny"
Lname	"Deol"
Email	"sunny.deol@gmail.com"
Dob	"2022-03-15"`

* **Notes:**

  <_API to request a single user should be ready soon._> 

<hr>

**Create Apartment**
----
  <_Adds a new apartment into the database_>

* **URL**

  http://localhost:8080/createApartment

* **Method:**
  
   `POST` 
  
*  **URL Params**

   <_None._>

* **Data Params**

   **Required:**
 
   `apt_no=[number]`
   `block_no=[number]`
   `room_count=[number]`
   `furniture_status=[text]`

   **Optional:**
 
   <_All parameters are compulsory!_>

* **Success Response:**
  
  <_No reaction programmed in as of now_>

  * **Code:** 200 <br />
    **Content:** `{ null }`

* **Sample Call:**

   Object { apt_no: 909, block_no: 9, room_count: 3, furniture_status: "Furnished" }

* **Notes:**

  <_A new apartment's information is fed into the database. Post insertion, database is updated accurately._> 

<hr>
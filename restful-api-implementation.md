# Important information for Deadline 3

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment.

</bloquote>

</details>

---

:pencil2: _List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning_

# Poll Routes

|  Resource name  |            Resource url            |    Resource description    | Supported Methods  | Implemented | Protected |
| :-------------: | :--------------------------------: | :------------------------: | :----------------: | :---------: | :-------: |
| PollCollection  |               /polls               |     Creates a new Poll     |     GET, POST      |     YES     |  PARTIAL  |
|  PollResource   |         /polls/<poll:poll>         |    Singular Poll object    | GET, PATCH, DELETE |     YES     |  PARTIAL  |
| UniquePollItems | /polls/<poll_id:poll_id>/pollitems | PollItems unique to a Poll |        GET         |     YES     |    NO     |

# PollItem Routes

|   Resource name    |           Resource url           |          Resource description          |    Supported Methods     | Implemented | Protected |
| :----------------: | :------------------------------: | :------------------------------------: | :----------------------: | :---------: | :-------: |
| PollItemCollection |            /pollitems            | Collection of user-specific poll-items |        GET, POST         |     YES     |    YES    |
|  PollItemResource  | /pollitems/<poll_item:poll_item> |        Singular PollItem object        | GET, POST, PATCH, DELETE |     YES     |  PARTIAL  |

# Auth routes

| Resource name |  Resource url  |               Resource description                | Supported Methods | Implemented | Protected |
| :-----------: | :------------: | :-----------------------------------------------: | :---------------: | :---------: | :-------: |
|   register    | /auth/register |                Creates a new User                 |       POST        |     YES     |    NO     |
|     login     |  /auth/login   | Authenticates user credentials, returns JWT token |       POST        |     YES     |    NO     |
|    profile    | /auth/profile  |  Returns authenticated User details from the JWT  |        GET        |     YES     |    YES    |

## API Design:

The API is built using Flask and provides functionality for managing polls and poll items. It includes routes for creating, retrieving, updating, and deleting polls and poll items. Additionally, authentication routes are available for user registration and login, ensuring secure access to the API.

## Routes:

### Authentication:

- **POST /auth/register:** Creates a new User
- **POST /auth/login:** Authenticates user credentials, returns a JWT access token on success
- **GET /auth/profile:** Validates JWT token, returns associated user details on success

### Polls:

- **POST /poll/create:** Creates a new poll with details such as title, description, expiration date, and privacy settings.
- **GET /poll/<poll_id>:** Get a singular Poll by id.
- **GET /poll/<poll_id>/pollitems:** Retrieves all poll items associated with a specific poll identified by its unique ID.
- **PATCH /poll/<poll_id>:** Updates the details of a specific poll, such as its title, description, or expiration date.
- **DELETE /poll/<poll_id>:** Deletes a specific poll identified by its unique ID.

### Poll Items:

- **POST /pollitems:** Creates a new poll item and associates it with a specific poll.
- **GET /pollitem/<poll_item_id>:** Retrieves details of a specific poll item identified by its unique ID.
- **PATCH /pollitem/<poll_item_id>:** Updates the details of a specific poll item, such as its description.
- **DELETE /pollitem/<poll_item_id>:** Deletes a specific poll item identified by its unique ID.

## Explanation:

- **Auth**: Authentication routes offer basic user management functionality, as well as the starting point for authenticated actions.

- **Polls:** Users can create polls with custom titles, descriptions, expiration dates, and privacy settings. They can also retrieve, update, and delete polls as needed. Additionally, users can fetch all poll items associated with a specific poll.

- **Poll Items:** Poll items represent individual options within a poll. Users can create, retrieve, update, and delete poll items. Each poll item is linked to a specific poll and can be accessed using its unique identifier.

## Overall, the API offers comprehensive functionality for managing polls and poll items, with authentication mechanisms in place to ensure security and user access control.

## Basic implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail).
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---

:pencil2: _You do not need to write anything in this section, just complete the implementation._

---

### RESTful API testing

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---

:pencil2: _Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests._

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

1. **Client-Server Separation:**

   - The API serves as the server, handling requests from clients. For example, when a client sends a `POST` request to create a new poll (`/polls`), the API receives and processes this request, managing the creation of the poll resource.

2. **Statelessness:**

   - Each request to the API contains all the necessary information for the server to understand and process the request. For instance, when creating a new poll (`POST /polls`), the client includes all the required data (such as title, description, expiration date) in the request body. The server processes this information without relying on any client-specific state stored on the server.

   Authenticated actions (`POST /auth/profile`) obey the same convention, checking for the presence of a Bearer access token in Authorization headers. If the token is present for the request, the token is validated and the resource is returned in the response.

3. **Uniform Interface:**

   - The API provides a uniform interface for interacting with resources, following standard HTTP methods:
     - `POST /polls`: Creates a new poll resource.
     - `GET /polls/<poll_id>/pollitems`: Retrieves all poll items associated with a specific poll.
     - `PATCH /polls/<poll_id>`: Updates the details of a specific poll.
     - `DELETE /polls/<poll_id>`: Deletes a specific poll.
     - `POST /pollitems`: Creates a new poll item.
     - `GET /pollitems/<poll_item_id>`: Retrieves details of a specific poll item.
     - `PATCH /pollitems/<poll_item_id>`: Updates the details of a specific poll item.
     - `DELETE /pollitems/<poll_item_id>`: Deletes a specific poll item.
##### Using PATCH instead of PUT
Using `PATCH` instead of `PUT` for updating poll information in your API is a strategic choice aimed at enhancing efficiency and precision. `PATCH` proves advantageous for selectively updating specific attributes of a poll—such as the `expiration date`—without affecting other existing data, like the `title` or `Description`. This method reduces data transmission and processing, streamlining interactions between the client and server. Conversely, `PUT` requires sending a complete representation of the poll, which increases the risk of unintended modifications if any attribute is accidentally omitted. Therefore, employing `PATCH` facilitates targeted updates, conserves bandwidth, reduces server load, and maintains data integrity by preventing unnecessary alterations to the resource.

- **Target specific attributes** of a resource for updates without affecting the entire resource.
- **Reduce bandwidth and processing** requirements by sending only the necessary data.
- **Prevent unintended data loss or modification**, which can happen if a complete resource representation is required but not fully provided.


4. **Layered System:**
   - We built a layered system architecture. It includes separate layers for controllers (handling request routing and processing), models (representing data structures and interactions with the database), and middleware (such as error handling). Each layer has a specific responsibility.
     We employ a layered system architecture comprising controllers, models, and middleware. Controllers, facilitated by Flask blueprints and Flask-RESTful resources, handle request routing and processing, acting as the interface between clients and servers. Models, implemented with Prisma models and DTOs, manage data structures and interactions with the database, encapsulating data access logic. Middleware, consisting of error handlers and custom functions, intercepts and processes requests and responses, enhancing functionality with tasks like authentication and logging.
5. **Addressability:**
We made this API as addressable as possible, featuring clearly defined endpoints for specific functionalities. For instance, user registration and login are managed through distinct endpoints `/auth/register` and `/auth/login`, both using `POST` methods to handle sensitive user information securely. The profile information can be retrieved via `/auth/profile` with a `GET` request, accessible only to authenticated users, demonstrating secure addressability. Additionally, the API offers structured endpoints for poll management, such as `/polls` for accessing and creating poll collections and `/polls/<poll:poll>` for specific operations on individual polls, supporting various HTTP methods like `GET`, `POST`, `PATCH`, and `DELETE`. Each endpoint is uniquely mapped to specific functions, making the system intuitive and efficient for users.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: _Write your text here_

`poll_item_id` and `poll_id` converters are used to identify PollItems and Polls. Property used is the ID of each resource. The choice of using converters this way was motivated by ease of use and tidiness. This format allows us to easily understand API's structure, existing routes and enable us to send requests to them.
## API Converters: Enhancing Usability and Maintainability

We utilize `PollItemConverter` and `PollConverter` to effectively handle `poll_item_id` and `poll_id` parameters, significantly enhancing the API's usability and maintainability. These converters abstract the complexity of data type mapping from URL parameters to Python objects, providing a centralized and error-free processing logic.

### Key Features

- **ID Property**: Utilizes the unique identifier (ID) of polls and poll items for database resource retrieval.
- **Sending Requests**: Simplifies client-side requests by using resource IDs in URLs, which are accurately interpreted by the server.

### Benefits

- **Direct Interaction**: Enables interaction with Python objects over string IDs, avoiding repetitive code and reducing error potential.
- **Clean API Structure**: Streamlines API routes, ensuring they are intuitive and easily maintainable.


---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

Data Transfer Objects (DTO) are used for validating request JSON fields and value types; this system can be further extended for more detailed checks.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

For the moment, no caching is implemented.

---

### Authentication

- **Authentication: ** The API provides endpoints for user registration to authenticate users. Users receive an access token for accessing protected routes.
Authentication in the API polls system is implemented statelessly using JSON Web Tokens (JWTs). This method ensures that each client request includes a valid token, carrying all necessary session information.

## How It Works

### Obtaining the Token:
- **User Logs In**: The client issues a `POST` request to the `/auth/login` endpoint with credentials.
- **Server Verifies Credentials**: The server checks the provided credentials against its stored data.
- **Token Generation**: A JWT is generated, embedding the user's ID (`sub`) and other claims, like expiration (`exp`).
- **Token Sent to Client**: The server returns the JWT in the response.

### Using the Token:
- **Client Stores Token**: The token is stored locally by the client application.
- **Client Includes Token in Requests**: The token is included in the `Authorization` header as a 'Bearer' token for subsequent requests.

### Example of a Tokenized Request:

```http
GET /api/polls HTTP/1.1
Host: localhost:5000
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```
## PATCH Request
Updating a specific poll's title:
### Example of when the tokens can be used:
They can be used for updating for example.
```http
PATCH /api/polls/123 HTTP/1.1
Host: localhost:5000
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
    "title": "Updated Poll Title"
}

```
Or Creating a new poll for instance:
## POST Request
Creating a new poll:

```http
POST /api/polls HTTP/1.1
Host: localhost:5000
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
    "title": "Favorite Programming Language",
    "options": ["Python", "JavaScript", "C#", "Java"]
}

```
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

The API implements a basic JWT-based authentication system. Protected routes check for a Bearer token in the `Authorization` header and validate it if present. On success the resource is returned, while failure results in a bad request response.

See [Poll routes](#poll-routes) for which routes are protected.

---

## Resources allocation

|                                 **Task**                                  | **Student**  | **Estimated time** |
| :-----------------------------------------------------------------------: | :----------: | :----------------: |
|                     add routes, writing, documenting                      | Emilia Pyyny |         15         |
| writing documentation, writing tests, fixing linter warnings, development | Janne Kerola |         14         |
|                                                                           |              |                    |
|          Add routes, writing and documenting                              |Errafay Amine |         14         |

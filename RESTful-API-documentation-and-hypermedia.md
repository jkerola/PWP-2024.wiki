# Important information for Deadline 4

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is recommended that all your resources are connected (linking to other resources). <strong>Anyhow, you cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>



![image](https://github.com/jkerola/PWP-2024/assets/71127359/cf72cb5d-07be-49df-bb87-c9c09bfcd3d0)

# Polling API Architecture

This diagram above outlines the architectural framework of the Polling API, focusing on the interaction between users, polls (both public and private), authentication, and voting mechanisms.

## Components

### API Entry Point

- The initial layer for user or system interactions with the API.
- Handles requests and routes them to appropriate services.

### Auth

Responsible for managing user authentication, including:

- **Register**: Allows new users to create accounts.
- **Login**: Enables users to log in and access secured features.
- **Profile**: Provides authenticated users with the ability to view and edit their profile information.

### User

- Represents an entity interacting with the API.
- Capable of creating, updating, or deleting polls. There are two types of polls:
  - **Public Poll**: Accessible by any user. Authentication is required for creating, updating, or deleting.
  - **Private Poll**: Restricted to authenticated users for all interactions.

### PollItem

- Represents a choice or question within a poll.
- Users can manage (create, update, delete) poll items in their polls and vote on them.

## Relationships

### Includes

- Both **Public** and **Private Polls** include **PollItems**, indicating a composition of multiple choices or questions.

### Votes

- Indicates the action taken by users to participate in polls.
- Both authenticated and unauthenticated users can vote on **PollItems** in public polls. Voting on private poll items typically requires authentication.

## Interactions

- Arrows between blocks represent the direction of actions. For example:
  - A user creating a public poll is represented by an arrow from the **User** block to the **Public Poll** block, labeled "Creates".

## Summary

This architectural diagram serves to clarify the key interactions and components within the Polling API, focusing on user authentication, public and private poll management, and the voting process.

---
---

---

# RESTful API documentation

## Resource relations

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Include a state diagram of your application, with all the application states. Each resource must be an application state. Describe also the state transitions. To build this diagram you should reuse the diagram created in DL1. You can use online tools such as <a href="https://www.draw.io/">draw.io or <a href="https://www.lucidchart.com/">lucidchart</a> to create the diagrams. You have an example in the following image

<img src="uploads/448d6edbd82d4784e9aff04dcbb1c60c/Forum_state_diagram.png"></img>

</bloquote>

</details>


## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API.

For all resources you must cover:

<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

Polling API Detailed Documentation
Authentication Endpoints
Register User (/auth.py)
Endpoint: /auth/register
Method: POST
Purpose: Registers a new user.
Request Body Example:

json
Copy code
{
  "username": "newUser",
  "password": "password123",
  "email": "user@example.com",
  "firstName": "First",
  "lastName": "Last"
}
Code Snippet from /auth.py:

python
Copy code
@auth_bp.route("/auth/register", methods=["POST"])
def register():
    # Extracts user details from the request
    register_dto = RegisterDto.from_json(request.json)
    # Attempts to create a new user, throws error if username is not unique
    User.prisma().create(data=register_dto.to_insertable())
    # Returns a success status code upon successful registration
    return Response(status=201)
Key Logic: Extracts user details from the request, attempts to create a new user, and handles unique username constraint.

User Login (/auth.py)
Endpoint: /auth/login
Method: POST
Purpose: Authenticates a user and returns an access token.
Request Body Example:

json
Copy code
{
  "username": "user123",
  "password": "securePassword"
}
Code Snippet from /auth.py:

python
Copy code
@auth_bp.route("/auth/login", methods=["POST"])
def login():
    # Extracts login credentials from the request
    login_dto = LoginDto.from_json(request.json)
    # Authentication logic: Finds user and verifies password
    user = User.prisma().find_first(where={"username": login_dto.username})
    if user and login_dto.verify(user.hash):
        # Generates a JWT token for authenticated user
        payload = {"sub": user.id, "username": user.username}
        token = JWTService.create_token(payload)
        return make_response({"access_token": token})
    # Responds with an Unauthorized status if authentication fails
    raise Unauthorized("unauthorized request")
Key Logic: Verifies user credentials and generates a JWT token for authenticated sessions.

Poll Items Endpoints (/poll_items.py)
Create Poll Item
Endpoint: /pollitems
Method: POST
Purpose: Creates a new poll item associated with a specific poll.
Request Body Example:

json
Copy code
{
  "pollId": "poll123",
  "description": "What's your favorite color?"
}
Code Snippet from /poll_items.py:

python
Copy code
@poll_items_bp.route("", methods=["POST"])
def post():
    # Extracts poll item details from the request
    pollitem_dto = PollItemDto.from_json(request.json)
    # Logic to ensure the poll exists for the given user before creating an item
    poll = Poll.prisma().find_unique(where={"userId": user.id, "id": pollitem_dto.pollId})
    if poll is None:
        raise NotFound("user has no polls matching given id")
    # Creates the poll item and returns success response
    poll_item = PollItem.prisma().create(data=pollitem_dto.to_insertable())
    return make_response(poll_item.model_dump(exclude=["poll"]), 201)
Key Logic: Validates the existence of the specified poll and creates a new poll item.

Polls Endpoints (/polls.py)
Create Poll
Endpoint: /polls
Method: POST
Purpose: Creates a new poll.
Request Body Example:

json
Copy code
{
  "title": "Favorite Programming Language",
  "description": "A poll to determine the favorite programming language",
  "expires": "2024-12-31T23:59:59Z",
  "multipleAnswers": false,
  "private": false
}
Code Snippet from /polls.py:

python
Copy code
@polls_bp.route("", methods=["POST"])
def post():
    # Extracts poll details from the request
    poll_dto = PollDto.from_json(request.json)
    # Creates a new poll with specified attributes
    poll = Poll.prisma().create(
        data={
            "userId": user.id,
            **poll_dto.to_insertable(),
        }
    )
    return make_response(poll.model_dump(exclude=["user", "items"]), 201)
Key Logic: Facilitates the creation of a new poll with specified attributes.



---

:pencil2: <em>Put the link to your API documentation here</em>

Follow the steps below to bring the database up  
https://github.com/jkerola/PWP-2024?tab=readme-ov-file#usage

and bring the API up  
https://github.com/jkerola/PWP-2024/tree/main/api#setup

then check swagger by browsing to  
http://127.0.0.1:5000/apidocs/

---

## Justification on Hypermedia Implementation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in this section. Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---

No hypermedia implemented at the moment. 

---

## Resources allocation

| **Task** | **Student** | **Estimated time** |
| :------: | :---------: | :----------------: |
| API documentation & development, wiki |   Emilia Pyyny          |        20h            |
|          |             |                    |
|          |             |                    |
|          |             |                    |

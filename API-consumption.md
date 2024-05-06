# Important information for Deadline 5

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** _(see course information at [Lovelace](http://lovelace.oulu.fi))_

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4.

In addition, you must include an auxiliary service that interacts with your API (and possibly the client).

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client

## Client application description

### Overview

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>

</bloquote>

</details>

---

The application is a service that provides anonymous and registered users the ability to vote on various polls. Registered users can create and modify poll topics and voteable items.

## The API provides a interface for authorized users to manage polls and poll-items and persist them in a database. It also provides security mechanisms for privating polls and user-management, plus documentation for bot-developers.

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

```mermaid
---
title: Use-case diagram
---
flowchart LR
	subgraph People
	anon(Anonymous user)
	auth(Authorized user)
	str(Strongly authorized user)
	end
	subgraph System
	user[User Resource]
	poll[Poll Resource]
	item[Item Resource]
	end

	anon --browses--> poll --includes-->item
	anon --registers--> user

	auth --creates--> poll
	auth --creates--> item --extends-->poll
	str --deletes-->user --includes--> poll


```

---

## Client design

### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

ASCII design documents and legend:

- `>`: link
- `[ text ]`: input field
- `( text )`: button
- `_text_`: active link

```
### Landing / Login
------------------------------------
_Home_	Polls	Admin
------------------------------------
Login
[ username ] [ password ] (Login)

>Register an account here


### Polls

------------------------------------
 Home  _Polls_	Admin
------------------------------------
Available Polls:
 - > My poll
 - > Another poll

> Create a new poll


### Admin

------------------------------------
 Home	Polls   _Admin_
------------------------------------
Users:
 - megatron95 (Delete)
 - drhoose (Delete)


### Creating a new poll

------------------------------------
 Home  _Polls_	Admin
------------------------------------
Poll:
  [ poll title ]
  [ poll description ]
  expires in [ DD/MM/YY ]
  private [x]

Items:
- [ item description ] (Delete)
(New)

(Create poll)
```

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

```mermaid
---
title: Screen sequence diagram
---
flowchart TD
	land[Landing page]
	polls[Polls page]
	poll[Poll details page]
	users[Users page]
	reg[Register page]
	npoll[New Poll]

	land --auth-only--> users
	land <--> polls
	land <--> reg

	reg --auth-only--> users
	reg --> polls

	polls --auth-only--> npoll
	npoll --> land
	npoll --auth-only--> users

	polls --> poll
	poll --> land
	poll --auth-only--> users

```

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: _Implement your client and include a few screenshots of the final version of the client to show that meets the requirements_

![Landing page](./static/landing.png)
_Landing page before logging in._

![Adding a new poll](./static/new_poll.png)
_Adding a new poll._

![Polls](./static/polls.png)
_List of available polls and creation link._

![Votes](./static/poll_details.png)
_Poll details and voting options._

![User management](./static/user_management.png)
_User management is protected via Strong Auth-Service._

# Auxiliary Service

## Service description

### Overview

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.).

</bloquote>

</details>

---

Strong Auth-service is a flask application which provides yet another layer of security to protected routes. It runs separately from the Polls API in container and is controlled via HTTP requests.

Administrators escalate user priviledges via POST requests to the Strong Auth-service.

When users attempt user-management operations with the Polls API, the polls API authenticates the users id via GET request with the strong-auth service.

If the user-id is priviledged, the API allows the operation to continue.

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

```mermaid
---
title: Strong auth example
---
sequenceDiagram
	participant Admin
	participant User
	participant A as Polls API
	participant S as Strong Auth-Service

	Note over S,Admin: Admin allocates priviledged users
	Admin ->> S: POST /users
	S ->> Admin: 200 OK
	Note over User, A: User attempts to access protected services
	User ->> A: GET /users
	A ->> S: GET /auth/<auth_user_id>
	S ->> A: 200 OK / 404 NOT FOUND
	A ->> User: List of users / Forbidden


	note over User, A: User attempts to delete another user
	User ->> A: DELETE /user/userId
	A ->> S: GET /auth/<auth_user_id>
	S ->> A: 200 OK / 404 NOT FOUND
	A ->> User: 204 / Forbidden

```

---

## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: _Do not need to write anything here. Implement your service_

---

## Resources allocation

|      **Task**      | **Student**  | **Estimated time** |
| :----------------: | :----------: | :----------------: |
| dev, documentation | Janne Kerola |         20         |
|                    |              |                    |
|                    |              |                    |
|                    |              |                    |
|                    |              |                    |

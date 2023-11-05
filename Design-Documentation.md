Table of Contents
=================

* [Document Revision History](#document-revision-history)
* [System Design](#system-design)
   * [System Architecture](#system-architecture)
   * [Class Diagrams and Data Models](#class-diagrams-and-data-models)
   * [Implementation Details](#implementation-details)
* [Testing Plan](#testing-plan)
   * [Unit Test & Integration Testing](#unit-test--integration-testing)
   * [Acceptance Testing](#acceptance-testing)

# Document Revision History
version 1.0 (2023/10/1): initial version 
<br>
version 1.1 (2023/10/15): updated backend class diagram and implementation details
<br>
version 1.2 (2023/11/5): updated acceptance testing 

# System Design 

## System Architecture

<img width="2483" alt="system-architecture" src="https://github.com/snuhcs-course/swpp-2023-project-team-9/assets/52521749/bee10dbc-444f-43d4-a170-8dbcb1ba3656">


## Class Diagrams and Data Models 

### Frontend Class Diagram

![app_arch (2) drawio](https://github.com/snuhcs-course/swpp-2023-project-team-9/assets/52521749/02e2b1e0-c656-4cad-ba8b-9091f8b6fab3)

### Backend Class Diagram

![backend](https://github.com/snuhcs-course/swpp-2023-project-team-9/assets/81066222/f66078c9-39fd-4ff3-8dd1-2e17be51499a)

### Data Models

![SWPP-LittleStudio](https://github.com/snuhcs-course/swpp-2023-project-team-9/assets/52521749/267bde37-d74d-41f3-beda-3e2e41455a3c)

## Implementation Details 

| Description             | Endpoint         | Method | Details                                     |
|-------------------------|------------------|--------|---------------------------------------------|
| List Drawings           | `/drawing`       | GET    | Retrieve multiple drawings.                  |
| Create Drawing          | `/drawing`       | POST   | Create a new drawing.                        |
| Get Single Drawing      | `/drawing/{id}`  | GET    | Retrieve a single drawing by its ID.         |
| Join Drawing            | `/drawing/{id}/join`  | POST   | Join a drawing created by a different user.  |
| Submit Single Drawing   | `/drawing/{id}/submit`  | Put    | Submit a drawing after completion.    |
| Upload Real-Time Drawing| `/drawing/{id}/canvas`| POST   | Upload real-time drawing updates.       |
| Register User           | `/user`          | POST   | Register a new user.                         |
| Login User              | `/user/login`    | POST   | Log in as a user.                            |
| Logout User             | `/user/logout`   | POST   | Log out the current user.                    |
| List Family Members     | `/family`        | GET    | Retrieve a list of the user's family members.|

### `GET /drawing`

##### Request

```typescript
interface DrawingListRequest {
    user_id: number;
}
```

##### Response

Retrieve multiple drawings.

```typescript
interface DrawingListResponse {
    drawings: Drawing[];
}

interface Drawing {
    id: number;  // Primary Key
    title: string;
    description: string;
    image_url: string;
    ai_image_url: string;
    gif_url: string;
    type: 'raw' | 'processed' | 'animated';
    host_id: number;
    participants: FamilyMemberResponse[];
    voice_id: number;
    created_at: Date;
    updated_at: Date;
}

interface FamilyMemberResponse {
    username: string;
    gender: 'Male' | 'Female' | 'Other';
    type: 'Parent' | 'Child';
}
```

### `POST /drawing`

##### Request

```typescript
interface DrawingCreateRequest {
    host_id: number;
}
```

##### Response

Submit a new drawing. 

```typescript
interface DrawingCreateResponse {
    id: number; 
    host_id: number; 
    invitation_code: string; // drawing의 id를 hash해서 생성 
    created_at: Date;
}
```

### `GET /drawing/{id}`

##### Response

Retrieve a single drawing by its ID. Returns a `Drawing` object.

```typescript
interface Drawing {
    id: number;  // Primary Key
    title: string;
    description: string;
    image_url: string;
    ai_image_url: string;
    gif_url: string;
    type: 'raw' | 'processed' | 'animated';
    user_id: number;
    voice_id: number;
    created_at: Date;
    updated_at: Date;
}
```

### `POST /drawing/{id}/join`

##### Request

```typescript
interface DrawingJoinRequest {
    user_id: number; 
    invitation_code: string;
}
```

### `POST /drawing/{id}/submit`

##### Request

```typescript
interface DrawingSubmitRequest {
    file: File; 
    title: string;
    description: string;
    host_id: number;
    voice_id: number;
}
```

##### Response

Submit a drawing after completion.

```typescript
interface Drawing {
    id: number;  // Primary Key
    title: string;
    description: string;
    image_url: string;
    ai_image_url: string;
    gif_url: string; 
    type: 'RAW' | 'PROCESSED' | 'ANIMATED';
    host_id: number;
    voice_id: number;
    created_at: Date;
    updated_at: Date;
}
```

### `POST /drawing/{id}/canvas`

##### Request

```typescript
interface DrawingCanvasRequest {
    id: number;  // Primary Key
    title: string;
    description: string;
    image_url: string;
    ai_image_url: string;
    gif_url: string;
    type: 'raw' | 'processed' | 'animated';
    user_id: number;
    voice_id: number;
    created_at: Date;
    updated_at: Date;
}
```

### `POST /user`

##### Request

```typescript
interface UserCreateRequest {
    username: string;
    password: string;  // sha256
    gender: 'Male' | 'Female' | 'Other';
    type: 'Parent' | 'Child';
}
```

##### Response

Register a new user.

```typescript
interface User {
    id: number;  // Primary Key
    username: string;
    password: string;  // sha256
    gender: 'Male' | 'Female' | 'Other';
    type: 'Parent' | 'Child';
    family_id: number;
    created_at: Date;
}
```

### `POST /user/login`

##### Request

```typescript
interface UserLoginRequest {
    username: string;
    password: string;
}
```

##### Response

Log in as a user. Returns a `User` object.

```typescript
interface User {
    id: number;  // Primary Key
    username: string;
    password: string;  // sha256
    gender: 'Male' | 'Female' | 'Other';
    type: 'Parent' | 'Child';
    family_id: number;
    created_at: Date;
}
```

### `POST /user/logout`

##### Response

Log out the current user. 

### `GET /family`

##### Response

Retrieve a list of the user's family members.

```typescript
interface FamilyResponse {
    users: User[];
}

interface User {
    id: number;  // Primary Key
    username: string;
    password: string;  // sha256
    gender: 'Male' | 'Female' | 'Other';
    type: 'Parent' | 'Child';
    family_id: number;
    created_at: Date;
}
```

# Testing Plan 

## Unit Test & Integration Testing 
The following frameworks will be used for unit tests. 

- Android: JUnit

- Django: pytest-django

Integration tests will be conducted through Travis CI.

In client, we will strive for 70% code coverage for both unit and integration tests. In server, we will strive for 75% code coverage for all API endpoints in integration tests. 

## Acceptance Testing 
Plans are to test following user stories. 

1. As an end user, I want to sign up, so that I can access and make use of the services provided by LittleStudio.
* **Scenario:** The end users clicks on the “Sign Up” button
    * **Given:** The end user is in the sign up page
    * **When:** The end user completes the registration process
    * **Then:** The end user should login and be redirected to the user main page

2. As an end user, I want to login, so that I can access and make use of the services provided by LittleStudio.
* **Scenario:** The end user clicks on the “Login” button
    * **Given:** The end user is in the login page
    * **When:** The end user inputs the correct credentials 
    * **Then:** The end user should login and be redirected to the user main page

3. As an end user, I want to jointly produce a unique piece of artwork, so that I can build shared memories and artworks.
* **Scenario:** The end user is in the main gallery page
    * **Given:** The end user has successfully logged in
    * **When:** The end user clicks on the “plus” button via the menu bar to either create a new drawing or join a drawing. All the (desired) collaborators join the waiting room. 
    * **Then:** The end users should be able to simultaneously draw on the canvas

4. As an end user, I want to add a title and description (+voice recording) to a finished drawing, so that I can provide context and narration for my drawing. 
* **Scenario:** The end user should be able to add context to their drawing 
    * **Given:** The end user has finished a drawing
    * **When:** The end user has added a title and description of the drawing 
    * **Then:** The end user should be redirected to the view drawing page and the submitted drawing should be added to the gallery page

5. As an end user, I want to view a specific drawing, so that I can appreciate the creativity provided by the animated drawing and view the details of that specific drawing. 
* **Scenario:** The end user should be able to see their drawing with the details 
    * **Given:** The end user has submitted a drawing
    * **When:** The end user has clicked on a specific drawing
    * **Then:** The end user should be able to see their drawing in three formats: the original collaborative drawing, an animated version of the drawing, and an animated GIF with intermediary checkpoints along with the title, date created, collaborators, description, and voice recording (if any) 
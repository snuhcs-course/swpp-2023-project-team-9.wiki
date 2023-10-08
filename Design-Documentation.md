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

# System Design 

## System Architecture

<img width="2483" alt="system-architecture" src="https://github.com/snuhcs-course/swpp-2023-project-team-9/assets/52521749/bee10dbc-444f-43d4-a170-8dbcb1ba3656">


## Class Diagrams and Data Models 

### Frontend Class Diagram

![frontend class diagram](https://github.com/snuhcs-course/swpp-2023-project-team-9/assets/52521749/8445ad50-e63c-40d8-9d12-acbe18effd2b)

### Backend Class Diagram

![backend diagram](https://github.com/snuhcs-course/swpp-2023-project-team-9/assets/52521749/1f010053-00e0-4434-8bb5-892003ccdc3c)

### Data Models
<img width="1211" alt="image" src="https://github.com/snuhcs-course/swpp-2023-project-team-9/assets/52521749/5b955146-57cb-4c7d-8b82-bdec362a485c">

## Implementation Details 

| Description             | Endpoint         | Method | Details                                     |
|-------------------------|------------------|--------|---------------------------------------------|
| List Drawings           | `/drawing`       | GET    | Retrieve multiple drawings.                  |
| Submit Drawing          | `/drawing`       | POST   | Submit a new drawing.                        |
| Get Single Drawing      | `/drawing/{id}`  | GET    | Retrieve a single drawing by its ID.         |
| View AI-Enhanced Drawing| `/drawing/ai`    | GET    | View drawings with AI enhancements.          |
| View Real-Time Drawing  | `/drawing/canvas`| GET    | Retrieve the real-time status of a drawing.  |
| Upload Real-Time Drawing| `/drawing/canvas`| POST   | Upload real-time drawing updates.            |
| Register User           | `/user`          | POST   | Register a new user.                         |
| Login User              | `/user/login`    | POST   | Log in as a user.                            |
| Logout User             | `/user/logout`   | POST   | Log out the current user.                    |
| List Family Members     | `/family`        | GET    | Retrieve a list of the user's family members.|

### `GET /drawing`

##### Request

```typescript
interface DrawingListRequest {
    userId: number;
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
    user_id: number;
    voice_id: number;
    created_at: Date;
    updated_at: Date;
}
```

### `POST /drawing`

##### Request

```typescript
interface DrawingCreateRequest {
    id: number;  // Primary Key
    title: string;
    description: string;
    image_url: string;
    user_id: number;
    voice_id: number;
}
```

##### Response

Submit a new drawing. 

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

### `GET /drawing/ai`

##### Response

View drawings with AI enhancements. 

```typescript
interface DrawingAiResponse {
    ai_image_url: string;
}
```

### `GET /drawing/canvas`

##### Response

Retrieve the real-time status of a drawing. Returns a `Drawing` object.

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

### `POST /drawing/canvas`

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

##### Response

Upload real-time drawing updates.

```typescript
interface DrawingCanvasResponse {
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
    * **When:** The end user clicks on the “plus” button via the menu bar to either create a new drawing or join a drawing
    * **Then:** The end users should be able to simultaneously draw on the canvas

4. As an end user, I want to add a title and voice record, so that I can provide context and narration for my artwork. 
* **Scenario:** The end user should be able to add context to their artwork 
    * **Given:** The end user has finished a drawing
    * **When:** The end user has added a title and voice recorded 
    * **Then:** The end user should be redirected to the artwork page

5. As an end user, I want to view my artwork in various versions, so that I can appreciate its evolution and creativity.
* **Scenario:** The end user should be able to see their artwork in three different formats
    * **Given:** The end user has finished a drawing, added a title, and voice recorded
    * **When:** The app has finished loading 
    * **Then:** The end user should be able to see their artwork in three formats: the original collaborative drawing, an AI-generated artwork inspired by the submitted drawing, and an animated GIF with intermediary checkpoints
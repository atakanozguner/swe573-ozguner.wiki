# Requirements List

## 1. User Management

### 1.1 Registration
- Users should be able to create an account by providing a username and password.
- Validation to ensure unique usernames.
- Error handling for invalid input or existing usernames.

### 1.2 Login
- Users should log in using their registered credentials.
- Display errors for invalid username/password combinations.
- Validation to check if username is registered.
### 1.3 Logout
- Users should log out securely, clearing session data.
- Prevent unauthorized access to user's posts after logout.

### 1.4 Session Management
- Maintain user sessions using secure cookies.
- Session expiration and renewal support.

---

## 2. Post Management

### 2.1 Create Posts
- Allow users to create a post with the following fields:
  - Title (required).
  - Description (required, can contain detailed stories).
  - Material, Length, Width, Height, Color, Shape, Weight, Location, Smell, Taste, Origin (all optional).
  - Tags with labels, descriptions, and links (optional).
  - Upload an image (optional).

### 2.2 View Posts
- List posts in paginated format on the **Posts** page.
- Display post details (title, description, metadata, tags, image) on a detailed view page.


### 2.3 Mark Posts as Resolved
- Post creators can mark posts as "resolved."
- Display the "resolved" status in the post details and on the posts list.

---

## 3. Hot Posts

### 3.1 Interest-Based Sorting
- Display posts on the **Hot** page, sorted by interest count in descending order.
- Include all post metadata and images.

---

## 4. Post Interactions

### 4.1 Comments
- Allow users to comment on posts.
- Display comments with usernames and timestamps.

### 4.2 Vote on Comments
- Allow upvoting or downvoting of comments.
- Display the net score for each comment.

### 4.3 Show Interest in a Post
- Users can toggle interest for a post (like/dislike feature).
- Count of interests should update dynamically.

---

## 5. Search Functionality

### 5.1 Search Posts
- Allow users to search posts by keywords in the title or description.
- Display results on the **Posts** page in paginated format.

---

## 6. Frontend-Backend Integration

### 6.1 Frontend URL Configurations
- Use environment variables for backend URLs.
- Ensure compatibility across local, development, and production environments.

### 6.2 CORS Compliance
- Backend should handle CORS requests for frontend communication.
- Include proper headers to allow cookie-based authentication (`credentials: include`).

---

## 7. Persistence

### 7.1 Data Storage
- Use a PostgreSQL database for all user, post, and comment data.
- Ensure database persistence even after container restarts using Docker volumes.

### 7.2 Image Storage
- Store uploaded images persistently using Docker volumes.
- Serve images directly through a URL.

---

## 8. Deployment

### 8.1 Dockerization
- Dockerize the entire application (frontend, backend, database).

### 8.2 AWS Deployment
- Ensure compatibility with AWS EC2 deployment.
- Configure Docker Compose for network accessibility.

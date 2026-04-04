# Endpoint Documentation (Specific API URLs)

The backend of the **EcoAventura** project, developed in **Laravel**, exposes a **REST API** that enables communication between the **React** frontend and the server.  
The API uses the **JSON** format for data exchange and follows REST best practices, including the use of standard HTTP methods and status codes.

## API Base URL

http://localhost:8000/api




## Main Endpoints

## Authentication (Public)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/login` | Logs in and returns an `access_token`. |
| `POST` | `/register` | Registers a new user on the platform. |
| `POST` | `/password/email` | Sends a password recovery link. |
| `POST` | `/password/reset` | Resets the password using a recovery token. |

---

##  Profile and User (Protected)
*Requires `Authorization: Bearer [token]`*

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/me` | Retrieves detailed information about the authenticated user. |
| `POST` | `/me/profile` | Updates profile data (name, bio) and uploads an avatar. |
| `PUT` | `/me/password` | Changes the current user's password. |
| `POST` | `/logout` | Invalidates the current token and logs out. |

---

##  Places and Destinations
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/places` | Public | Lists all active tourist attractions. |
| `GET` | `/places/{id}` | Public | Retrieves details, photos, and reviews for a place. |
| `GET` | `/categories` | Public | Lists the categories (Ecotourism, Glamping, etc.). |
| `POST` | `/places` | Protected | Creates a new place (Members/Admins only). |
| `POST` | `/places/{id}/chat` | Public | Consults the specialized chatbot for that place. |

---

##  Interaction and Social (Restricted)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/places/{id}/reviews` | Publishes a review and rating for a place. |
| `GET` | `/favorites` | Lists the places saved as the user's favorites. |
| `POST` | `/favorites` | Adds a place to favorites (body: `place_id`). |
| `DELETE` | `/favorites/{id}` | Removes a place from the favorites list. |
| `GET` | `/notifications` | List of notifications (responses to requests, etc.). |

---

##  Administration (Admin Only)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/admin/dashboard` | Retrieves system metrics and statistics. |
| `GET` | `/admin/users` | Lists and manages all registered users. |
| `GET` | `/admin/places/pending` | List of places requiring approval to go public. |
| `PATCH` | `/admin/partner-requests/{id}/approve` | Approves a user's request to become a partner. |
| `GET` | `/admin/reviews` | Monitor all comments awaiting moderation. |

---

##  Implementation Notes
1. **Headers:** Make sure to send `Accept: application/json` in all requests.
2. **Images:** The `/me/profile` endpoint accepts `multipart/form-data` to process avatar uploads.
3. **CORS:** The API is configured to allow requests from the frontend origin (usually `http://localhost:5173`).


# Asynchronous Messages

The **EcoAventura** system handles **asynchronous messages** to improve performance and the user experience, preventing blocks during the execution of processes that do not require an immediate response.

These messages are primarily handled through:

- **Asynchronous HTTP requests** from the React frontend using `fetch` or `axios`.
- **JSON responses** with appropriate HTTP status codes.
- **Promise handling** to check for success or error in requests.

## Example of an asynchronous message

```js
axios.get(‘/api/routes’)
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error(error);
  });

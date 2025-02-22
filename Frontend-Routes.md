## AUTHENTICATION
| Method | Route      | Description                                                |
|--------|------------|------------------------------------------------------------|
| `GET`  | `/login`   | This page displays a login form.                           |
| `POST` | `/login`   | This page displays a user authorization (login and redirect). |
| `GET`  | `/signup`  | This page displays a signup form.                          |
| `POST` | `/signup`  | This is a new user creation page.                          |
| `POST` | `/logout`  | This page logs out the user.                               |

---

## PETS
| Method   | Route                | Description                                                        |
|----------|----------------------|--------------------------------------------------------------------|
| `GET`    | `/pets/:id`          | Displays a specific pet/home page.                                 |
| `GET`    | `/user/pets`         | Displays all of user's pet listings.                               |
| `GET`    | `/user/pets/:id`     | Displays one of user's pet listing and its details.                |
| `GET`    | `/user/pets/new`     | Displays a new pet creation form                                   |
| `POST`   | `/user/pets`         | Creates a new pet (redirects to `/pets/:id`).                      |
| `GET`    | `/user/pets/:id/edit`| Displays a pet update form (owner only).                           |
| `PUT`    | `/user/pets/:id`     | Saves changes to the pet (updates, for owner only).                |
| `DELETE` | `/user/pets/:id`     | Deletes the pet (owner only, redirects to `/pets`).                |

---

## MATCHES
| Method   | Route                 | Description                                                                 |
|----------|-----------------------|-----------------------------------------------------------------------------|
| `GET`    | `/matches`            | Displays all approved matches of the current user                           |
| `POST`   | `/matches/:petId`     | Sends a match request for a pet (swipe right on `/pets/:id`).               |
| `DELETE` | `/matches/:petId`     | Removes a match (unmatch/swipe left on `/pets/:id`).                        |
| `PUT`    | `/matches:/id/status` | Approves/Rejects a match (owner only, updates status to APPROVED/REJECTED)  |


---

## REVIEWS
| Method   | Route                                    | Description                                                        |
|----------|------------------------------------------|--------------------------------------------------------------------|
| `GET`    | `/user/reviews`                          | Displays all reviews written by the current user                   |
| `GET`    | `/:userId/reviews`                       | Displays all reviews that belong to a pet owner                    |
| `POST`   | `/:userId/reviews`                       | Creates a new review (form submission, only for authorized users). |
| `PUT`    | `/user/reviews/:reviewId`                | Updates the review (owner only).                                   |
| `DELETE` | `/user/reviews/:reviewId`                | Deletes the review (owner only).                                   |

---

## CHAT HISTORY
| Method    | Route                             | Description                                                                   |
|-----------|-----------------------------------|-------------------------------------------------------------------------------|
| `GET`     | `/conversations`                  | Displays all conversations involving current user (latest message per chat)   |
| `GET`     | `/chat/:receiverId?petId=:petId`  | Displays conversation history between two users for a specified pet           |
| `PATCH`   | `/chat/:receiverId/read `         | Marks messages as READ when a user views the chat                             |
| `DELETE`  | `/chat/:receiverId`               | Deletes a conversation between two users                                      |
| WEBSOCKET | `ws://server/chat/connect`        | Opens WEBSOCKET connection for real-time messaging                            |
| WEBSOCKET | `ws://server/chat/send`           | Sends a message instantly                                                     |
| WEBSOCKET | `ws://server/chat/receive`        | Receives a message instantly                                                  |



---
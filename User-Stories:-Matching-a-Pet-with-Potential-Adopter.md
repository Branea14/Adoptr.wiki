As a pet adopter,
I want to browse and match with adoptable pets based on my location and preferences,
So that I can find a pet that suits my lifestyle and is available for adoption near me.

**Acceptance Criteria:**

* Users can create an account and set their location.

* Users can browse adoptable pets with filtering options (e.g., species, breed, age, size, adoption status, proximity).

* Users can view all pets, create new pet listings, update existing pet listings, and delete pet listings.

* The system automatically suggests pets based on the user's location using Geohashing for filtering and Haversine for sorting.

* Users can swipe right to express interest in a pet and swipe left to skip.

* If a user and a pet lister both express interest, a match is created, and a chat session is enabled.

* Users can view matched pets, add pets to matches, resend friend requests (update), and remove pets from matches.

* The chat allows real-time communication via WebSockets.

* Users can view all messages, create messages, update messages, and delete messages in chatrooms.

* Pet listers can update the adoption status of a pet (Available, Pending, Adopted).

* Users can leave reviews for pet listers after a successful adoption.

* Users can view all reviews on a pet, create a review, update existing reviews, and delete reviews.

* User authentication and authorization are required for accessing the platform.

* A proximity component is used for filtering pets based on location.

**BONUS:** Organizations can be managed by users with specific roles:

* View all organizations

* Create new organizations

* Update existing organizations

* Delete organizations
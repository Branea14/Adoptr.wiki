{
  session: {
    user: null | { id, firstName, lastName, username, email, ... } // Stores the authenticated user
  },
  pets: {
    allPets: {}, // { [petId]: { petData } } - Stores all pets
    userPets: {}, // { [petId]: { petData } } - Pets created by the current user
    selectedPet: null // Stores details of a selected pet
  },
  matches: {
    approvedMatches: {}, // { [matchId]: { matchData } }
  },
  reviews: {
    userReviews: {}, // { [reviewId]: { reviewData } }
    ownerReviews: {}, // { [reviewId]: { reviewData } } - Reviews for a specific owner
  },
  chat: {
    conversations: {}, // { [receiverId]: { latestMessage, updatedAt } }
    messages: {} // { [messageId]: { messageData } } - Chat history between users
  },
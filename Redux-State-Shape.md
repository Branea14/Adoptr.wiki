```
const mockReduxStore = {

  session: {
    user: { 
        id: 1,
        firstName: John, 
        lastName: Smith, 
        username: JohnLovesDogs, 
        email: john.smith@io.com,
        household: {kids: false, otherPets: dogsOnly},
        petExperience: current,
        yard: true,
        idealAge: young, 
        idealSex: noPreference,
        idealSize: noPreference, 
        lifestyle: active,
        careAndBehavior: houseTrained,
        idealBreed: null,
        geohash: '', 
        latitude: 12.344
        longitude: 13.445
    } 
  },

  pets: {
    allPets: { 
        1: { petData }, 
        2: { petData }...
    },
    userPets: {
        1: { petData }, 
        2: { petData }, 
    }, 
    selectedPet: {
        id: 2,
        name: "Milo",
        sellerId: 2,
        description: "An adorable pup looking for a new home.",
        breed: "Beagle",
        geohash: "efgh5678",
        latitude: 40.7128,
        longitude: -74.0060,
        age: "puppy",
        sex: "female",
        size: "small",
        household: { kids: false, otherPets: "none" },
        vaccinated: false,
        color: "brown",
        careAndBehavior: { houseTrained: false },
        ownerSurrender: true,
        daysOnAdoptr: 5,
        adoptionStatus: "Pending Adoption",
        loveLanguage: "treats",
        lifestyle: "laidback",
        createdAt: "2024-02-01T10:00:00Z",
        updatedAt: "2024-02-02T10:00:00Z",
        PetImages: [
            { id: 3, url: "image-url-3", preview: true }
        ]
    }
  },

  matches: {
    approvedMatches: {
        1: { 
            id: 1,
            userId1: 1, // The user who initiated the match
            userId2: 5, // The other user involved in the match
            petId: 6,
            status: "APPROVED",
            createdAt: "2024-01-01T12:00:00Z",
            updatedAt: "2024-01-01T12:00:00Z"
        },
    },
    requestedMatches: {
        2: { 
            id: 2,
            userId1: 1, // The user who initiated the match
            userId2: 6, // The other user involved in the match
            petId: 8,
            status: "REQUESTED",
            createdAt: "2024-01-01T12:00:00Z",
            updatedAt: "2024-01-01T12:00:00Z"
        },
    }
  },

  reviews: {
    userReviews: { //reviews the current user wrote
        1: { 
            id: 1, 
            petId: 9,
            reviewerId: 1, 
            review: 'very responsive! love my new pup!',
            stars: 5
        } 
    },
    ownerReviews: { //reviews of the current user
        1: { 
            id: 1, 
            petId: 1,
            reviewerId: 10, 
            review: 'love my new puppy!',
            stars: 5
        }  
    }
  },

  chat: {
    conversations: {
        2: {
            receiverId: 2,
            latestMessage: "Hey, I'm interested in adopting!",
            updatedAt: "2024-02-20T12:01:00Z" 
        },
        3: {
            receiverId: 3,
            latestMessage: "Thanks for the update!",
            updatedAt: "2024-02-19T15:30:00Z"
        }
    },
    messages: { //chat history between users
        1: { 
            id: 1,
            senderId: 1,
            receiverId: 2,
            petId: 6,
            content: "Hey, I'm interested in adopting!",
            status: "READ",
            createdAt: "2024-02-20T12:00:00Z",
            updatedAt: "2024-02-20T12:01:00Z"
        }
    }
  }

}
```
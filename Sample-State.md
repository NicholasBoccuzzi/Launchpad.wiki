```
{
  entities: {
    projects: {
      1: {
        id: 1,
        title: "Pet tracker 2.0",
        currentFunding: 1250000,
        goal: 1000000,
        funded: true,
        category: "technology",
        summary: "Worlds most advanced leash attachment for tracking your pet's location.",
        body: "using the latest in technologies, we here at puppy studios....",
        rewardsIds: [1]
        updatesIds: [4]
        creatorId: 1,
        likes: 12,
        daysRemaining: 26
      },
      2: {
        id: 2,
        title: "The Ultimate Pizza Book",
        currentFunding: 0,
        goal: 20000,
        funded: false,
        category: "books",
        summary: "Worlds most advanced leash attachment for tracking your pet's location.",
        body: "This is the ultimate pizza recipe book......",
        rewardsIds: [2,3],
        updatesIds: [1,2,3]
        imgUrl: "https://images-na.ssl-images-amazon.com/images/I/61sm7fqlwyL.jpg",
        creatorId: 3,
        likes: 0,
        daysRemaining: 1
        commentIds: [1,5,7,12,60]
      }
     },
    users: {
      11: {
        currentUserId: 11,
        username: "coolDude",
        email: "cooldudesemail@aol.com",
        location: "Boston, MA",
        backedProjects: {1: {title: "Pet Tracker 2.0", pledgeAmount: $75, rewardId: 1}},
        createdProjectIds: [12],
        profileImgUrl: "https://t3.rbxcdn.com/8eb6d047bcda899f3b264e41d1982f45",
        commentIds: [1,3,7]
        // There is a comments page for a user.
      }
      22: {
        id: 22,
        username: "ballIsLife",
        email: "lifetimeballer@gmail.com",
        location: "New York, NY",
        backedProjects: {1: {title: "Pet Tracker 2.0", pledgeAmount: $75, rewardId: 1}},
        createdProjectIds: [],
        imgUrl: "https://www.my-wall-decal.com/img/wall_decal_basketball_player_03_s.jpg",
        commentIds: [5, 12]
      },
      33: {
        id: 33,
        username: "blue_toucan",
        email: "iamabird@yahoo.com",
        location: "San Francisco, CA",
        createdProjectIds: [],
        backedProjects: {},
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        commentIds: [60]
      }
    },
   comments: {
      1: {
        id: 1
        body: "I can't believe it! "
        userId: 11
        projectId: 1
      },
      2: {
        id: 2
        body: "Hello!"
        userId: 510
        projectId: 14
      }
    },
   category: {
      1: {
        id: 1,
        name: "books", 
        projectIds: [2,4,10,14,18,19,20]
      },
      2: {
        id: 2,
        name: "technology", 
        projectIds: [1,3,5,6,7,8,13,15]
      },
      3: {
        id: 3,
        name: "games", 
        projectIds: [7,9,11,15,17]}
     }
   },
  rewards: {
      1: {
        id: 1
        title: "the pet tracker device!",
        description: "you will receive one of these!",
        estimatedDelivery: "June 2018",
        pledgeAmount: "$75",    
        userIds: [1,5,6]
        projectId: [1]
   }
      2: {
        id: 2,
        title: "the pizza book",
        description: "you get the book!",
        estimatedDelivery: "May 2018",
        pledgeAmount: "$20",
        userIds: [2,3,4]
        projectId: [2]
   }
  },
  updates: {
      1: {
        id: 1,
        title: "We are funded",
        body: "I can't believe it!",  
        projectId: [1]
   }
      2: {
        id: 2,
        title: "The pizza book is going to be amazing!",
        body: "Love how the book is coming together.",
        projectId: [2]
   }
  }
 }
 ui: {
   loading: true/false,
   searchBar: open/closed,
   exploreMenu: open/closed
 },
  errors: {
    login: [],
    signUp: [],
    projectForm: [],
    comment: [],
    
  },
  session: {
    currentUserId: 11
  }
}
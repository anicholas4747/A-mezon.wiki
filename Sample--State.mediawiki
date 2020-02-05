{
  entities: {
    anime: {
      1: {
        id: 1,
        title: "Cowboy Bebop",
        description: "The futuristic adventures of an easygoing bounty hunter and his partners.",
        genre: "action",
        release_year: 1998,
        price: 30,
        studio_id: 1
      },
      2: {
        id: 2,
        title: "Tengan Toppa  Gurren Lagann",
        description: "This Japanese anime is set in a make-believe future in which humans have been forced to live in isolated underground villages, where they constantly must burrow deeper into the Earth to escape the frequent earthquakes that wreak havoc on their way of life. In this world, two orphans named Simon and Kamina resolve to find a way to dig their way back to the surface, where they hope to make peace with the Beastmen and their robots who terrorize their human prey.",
        genre: "adventure",
        release_year: 2007,
        price: 25,
        studio_id: 2,
      },
      3: {
        id: 3,
        title: "Dragon Ball Z",
        description: "'Dragon Ball Z' follows the adventures of Goku who, along with the Z Warriors, defends the Earth against evil.",
        genre: "shounen",
        release_year: 1989,
        price: 9000,
        studio_id: 3
      }
    },
    studios: {
      1: {
        id: 1,
        name: "Sunrise"       
      },
      2: {
        id: 2,
        name: "Trigger"
      }
    },
    users: {
      11: {
        id: 11,
        username: "weebster1",
        authoredReviewsIds: [1, 3],        
      },
      25: {
        id: 25,
        username: "kawaiis3npai",
        authoredReviewsIds: [2],
      }
    },
    reviews: {
      1: {
        id: 1,
        title: "kakarooot",
        body: "yo, goku is the goat. so much nostalgia watching this show as an adult, 10 out of 10, loved it",
        rating: 10,
        author_id: 11,
        anime_id: 3,
      },
      2: {
        id: 2,
        title: "miss you aniki",
        body: "this show was great through the midway point but after that.. it just wasn't the same. i'm still crying",
        rating: 8,
        author_id: 25,
        anime_id: 2,
      },
      3: {
        id: 3,
        title: "gg space cowboy",
        body: "the journey was incredible, but that ending left me with the real folk blues. a must watch anime from the 90s",
        rating: 9,
        author_id: 11,
        anime_id: 1,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
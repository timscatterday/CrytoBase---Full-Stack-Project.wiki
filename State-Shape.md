{
  entities: {
    assets: {
      1: {
         name = 'Bitcoin'
         price = '23.50'
      },
      2: {
         name = 'Ethereum'
         price = '23.50'
      },
      3: {
         name = 'XRP'
         price = '23.50'
      }
    },
    users: {
      1: {
        id: 11,
        username: "timscatterday",
        followed_assets: [1, 3],        
      },
      2: {
        id: 22,
        username: "blue_toucan",
        authoredChirpIds: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    WatchList: {
      1: {
        likerId: 11,
        chirpId: 1,
      },
      2: {
        likerId: 25,
        chirpId: 1,
      },
      3: {
        likerId: 25,
        chirpId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
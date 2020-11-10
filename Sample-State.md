{
  **entities**: {
    _users_: {
      1: {
        id: 1,
        username: "PirateKing",
        email: "Luffy@strawhats.com"
      },
      2: {
        id: 2,
        username: "Lord_Seventh",
        email: "Naruto@konoha.gov",
      },
      3: {
        id: 3,
        username: "Getsuga_Tenshō",
        email: "Ichigo@soul.society.org",
     }
    },

    _photos_: {
      1: {
        id: 1,
        user_id: 1,
        album_id: 1,
        title: "The best nakama in the sea",
        description: "Selfie with the crew before setting out on a new adventure",
        photo_url: "https://i.pinimg.com/originals/1f/34/38/1f343812a828386395dd342cde036b58.jpg"
      },
      2: {
        id: 2,
        user_id: 2,
        album_id: 1,
        title: "Good old days",
        description: "My favorite picture of good old team 7",
        photo_url: "https://naruto.fandom.com/wiki/Team_7?file=Team_Kakashi.png"
      },
      3: {
        id: 3,
        user_id: 3,
        album_id: 2,
        title: "Soul Society Sunset",
        description: "Captured the sun as it set on the soul society",
        photo_url: "https://anime.desktopnexus.com/get/1678195/?t=02arqbhac14hmvccq0phvm67f55faa080e8314d"
      }
    },

    _albums_: {
      1: {
        id: 1,
        user_id: 1,
        name: "Adventures",
        description: "Pictures of all my adventures at sea",
      },
      2: {
        id: 1,
        user_id: 2,
        name: "Throwbacks",
        description: "All the photos I could find of a younger me",
      },
      3: {
        id: 1,
        user_id: 3,
        name: "Scenery",
        description: "Landscape photos of all the best scenery I've come across",
      }
    },
    
    _comments_: {
      1: {
        id: 1,
        author_id: 1,
        body: "WOW, save me a plate!"
      },
      2: {
        id: 2,
        author_id: 2,
        body: "Woah, beautiful shot. Where'd you take this?"
      }
    },

    _tags_: {
      1: {
        id: 1,
        name: "Landscape",
      },
      2: {
        id: 2,
        name: "Selfie",
      },
      3: {
        id: 3,
        name: "ThrowBack",
      },
      4: {
        id: 4,
        name: "Family",
      }
    },

    _tags join_: {
      1: {
        tag_id: 4,
        photo_id: 2
      },
      2: {
        tag_id: 3,
        photo_id: 1
      }
    },

    _Photos Albums_: {
      1: {
        album_id: 1,
        photo_id: 3
      },
      2: {
        album_id: 2,
        photo_id: 1
      }
    }
  },

  **ui**: {
    loading: true/false
  },

  **errors**: {
    login: ["Incorrect username and/or password. Please try again"],
  },
  
  **session**: { currentUserId: 3 }
}
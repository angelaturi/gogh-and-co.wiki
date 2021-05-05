```js
{
    entities: {
        users: {
             5: {
                id: 5,
                username: "Surreal-Killer",
                name: "Emma Baxter",
             },
             6: {
                id: 6,
                username: "One-for-the-Monet",
                name: "Angela Turi",
             },
             7: {
                id: 7,
                username: "A-Mee-Gogh",
                name: "Lauren Turi",
             },
     artworks: {
            12: {
                id: 12,
                title: "The Persistence of Memory",
                creator: "Salvador Dalí",
                date_created: 1931,
                color: "brown",
                style: "Surrealism",
                medium: "oil on canvas",
                museum: "Museum of Modern Art",
             },
            24: {
                id: 24,
                title: "The Starry Night",
                creator: "Vincent van Gogh",
                date_created: 1889,
                color: "blue",
                style: "Impressionism",
                medium: "oil on canvas",
                museum: "Museum of Modern Art",
             },
            33: {
                id: 33,
                title: "Agapanthus",
                creator: "Claude Monet",
                date_created: 1914-26,
                color: "purple",
                style: "Impressionism",
                medium: "oil on canvas",
                museum: "Museum of Modern Art",
             },
   favorites: {
             4: {
                id: 4,
                favoriter_id: 5,
                artwork_id: 12,
             },
            14: {
                id: 14,
                favoriter_id: 7,
                artwork_id: 24,
             },
            29: {
                id: 29,
                favoriter_id: 6,
                artwork_id: 33,
             },
   galleries: {
             2: {
                id: 2,
                title: "nature",
                description: "flowers, trees galore",
             },
            13: {
                id: 13,
                title: "bits and bobs",
                description: "cool things to look at",
             },
           17: {
                id: 17,
                title: "places",
                description: "my favorite places in the world",
             },
collected_artworks: {
           10: {
                id: 10,
                gallery_id: 17,
                artwork_id: 24,
           },
           15: {
                id: 15,
                gallery_id: 2,
                artwork_id: 33,
           },
           36: {
                id: 36,
                gallery_id: 13,
                artwork_id: 12,
           },
    },
    ui: {
        loading: false,
        modal: "signup"
    },
    session: {
        currentUserId: 6,
        currentFavorites: [6,7]
    },
    errors: {
        login: ["Wrong password. Try again."],
    },


```
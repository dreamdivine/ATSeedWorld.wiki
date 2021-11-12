```js
 {
   entities: {
      user: {
          1: {
            id: 1,
            email: "Omar@gmail.com",
            firstName: "Omar",
            lastName: "Soriano",
            birthday: 01-11-1989,
          },
          2: {
            id: 2,
            email: "Rashmi@gmail.com",
            firstName: "Rashmi",
            lastName: "Tuladhar",
            birthday: 01-12-1989,
            },
          3: {
            id: 3,
            email: "Anusha@gmail.com",
            firstName: "Anusha",
            lastName: "Tuladhar",
            birthday: 01-13-1989,
          }
        },
      
      seed-listings: {
          1: {
            id: 1,
            title: "CHOCOLATE CHERRY SUNFLOWER",
            price:  4,
            category: flower,
            type: "sunflower",
            seed_count: 10,
            description: 'Enter an alternate galaxy when you step into the Chocolate Cherry sunflower patch. The petals range from deep 
            obsidian to rich chocolate and black cherry and burst forth from deep onyx centers like a supernova.'
            }, 
          2: {
            id: 2,
            title: "KEE'S ORANGE MARIGOLD",
            price:  3,
            type: "marigold",
            category: "flower",
            seed_count: 10,
            description: 'The brightest orange marigolds we have seen! This massive and magnificent marigold was selected by the late, Kees 
            Sahin, a famous Dutch flower breeder. Sahin had set out to select the most vivid orange color to make a truly memorable 
            marigold, the result is a high octane tangerine bloom that really pops! ',
            },
          3: {
            id: 3,
            title: "RED SUN SUNFLOWER",
            price:  30,
            type: "sunflower",
            category: flower,
            description: 'Stately branching plants reaching 5-6 feet tall are covered with dozens of ornamental blooms. Red to red-orange 
            single flowers are highlighted with a hint of yellow around the centers. Blooms over a very long season, attracting bees and 
            butterflies. Later, the tiny seeds attract birds.',
            }
          },
      basket: {
        1: {
          id: 1,
          userId: 1,
          quantity: 3,
          seed_listingId: s1,
          },
        2: {
          id: 2,
          userId: 2,
          quantity: 1,
          seed_listing_id: s3
          },
        b3: {
          id: b3,
          userId: 3,
          quantity: 3,
          seed_listing_id: s1
        }
      },
      reviews: {
        1: {
          id: 1,
          body: "bad germination rate",
          buyerId: 1,
          seed_listingId: 1,
          rating: 1
        },
        2: {
          id: 2,
          body: "50% germination rate",
          userId: 2,
          seed_listingId: 2,
          rating: 2,
        },
        3: {
          id: 3,
          body: "great germination rate; i am very surprised",
          userId: 3,
          seed_listingId: 3,
          rating: 5 
        }
      }
    },
   errors: {
        logIn: "Incorrect username/password",
        signUp: "Password and username cannot be blank/password must be at least 6 characters long",
        reviewForm: "Review body cannot be blank",
        reviewRating: "User must pick a rating"
      },
   session: {
        currentUser: 1
    }

 };
         
          

  
     
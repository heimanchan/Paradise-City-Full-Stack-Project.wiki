```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "nedjohnson",
        firstName: "Ned",
        lastName: "Johnson",
      },
      2: {
        id: 2,
        username: "ryancheese",
        firstName: "Ryan",
        lastName: "Mapa",
      },
      3: {
        id: 3,
        username: "davechan",
        firstName: "Dave",
        lastName: "Chan",
      },
      4: {
        id: 4,
        username: "alecning",
        firstName: "Alec",
        lastName: "Ning",
      },
      5: {
        id: 5,
        username: "cindyke",
        firstName: "Cindy",
        lastName: "Ke",
      },
      6: {
        id: 6,
        username: "sallyjohnson",
        firstName: "Sally",
        lastName: "Johnson",
      },
      7: {
        id: 7,
        username: "whatifkevin",
        firstName: "Kevin",
        lastName: "Bai",
      },
    },

    spots: {
      1: {
        id: 1,
        title: "Large Pirvate Room Downtown! Two Guests, Pets Welcome",
        price: 79,
        maxGuests: 4,
        numBeds: 2,
        numBedrooms: null,
        amenitites: ["WiFi", "Hair Dryer", "Laundry", "A/C", "Heater"],
        description: "Large private room in downtown SF, 5 mins walk to Union Square, Chinatown and finanical districts.",
        address: "242 Powell St, SF, CA 94102",
        ratings: 5
      },
      2: {
        id: 2,
        title: "5000sqft. Mansion in SF! New Furbished.",
        price: 799,
        maxGuests: 20,
        numBeds: 10,
        numBedrooms: 4,
        amenitites: ["WiFi", "Hair Dryer", "Laundry", "A/C", "Heater", "Garage", "pool"],
        description: "Recently refurbished mansion with 5000 sqft. in area. There is a 4 slots garage and a 200m long swimming pool.",
        address: "2000 Washington St, SF, CA 94109",
        ratings: 5
      },
      3: {
        id: 3,
        title: "Best Room for Couples, 1 min to MTR Station",
        price: 99,
        maxGuests: 2,
        numBeds: 1,
        numBedrooms: 1,
        amenitites: ["WiFi", "Hair Dryer", "A/C"],
        description: "150 sqft room and 1 min away Mongkok MTR Station, Lady Street, and Langham Place.",
        address: "100 Portland St, Mongkok, Hong Kong",
        ratings: 3.5
      },
      4: {
        id: 4,
        title: "New Room Close to Ximending Shopping Area!",
        price: 59,
        maxGuests: 2,
        numBeds: 1,
        numBedrooms: 1,
        amenitites: ["WiFi", "Hair Dryer", "A/C"],
        description: "5mins walking distance to Ximen Station",
        address: "108, Taiwan, Taipei City, Wanhua District, Xining Rd",
        ratings: 4.5

      },
      5: {
        id: 5,
        title: "Lovely Apartment in Quiet Neighborhood",
        price: 39,
        maxGuests: 8,
        numBeds: 8,
        numBedrooms: 2,
        amenitites: ["WiFi", "Hair Dryer", "A/C"],
        description: "Reasonable Price in quiet and safe neighborhood of Paris. Lots of restaurants within 10 mins walk.",
        address: "32 Rue des Plantes, 75014 Paris, France",
        ratings: 5
      },
    },

    bookings: {
      1: {
        id: 1,
        spotId: 3,
        ownerId: 1,
        guestId: 2,
        startDate: 2 / 20 / 2019,
        endDate: 2 / 23 / 2019,
        numGuests: 2
      },
      2: {
        id: 2,
        spotId: 2,
        ownerId: 2,
        guestId: 3,
        startDate: 3 / 20 / 2019,
        endDate: 3 / 29 / 2019,
        numGuests: 15
      },
      3: {
        id: 3,
        spotId: 5,
        ownerId: 4,
        guestId: 6,
        startDate: 4 / 2 / 2019,
        endDate: 5 / 2 / 2019,
        numGuests: 2
      },
    },

    reviews: {
      1: {
        id: 1,
        spotId: 1,
        authorId: 2,
        ratings: 5,
        body: "CHEESE!"
      }
    },

    ui: {
      showModal: ture/false,
      loading: true/false,
    },

    errors: {
      login: ["Cannot Find User", "Incorrect password. Try again."],
      dateForm: ["End Date must be after Start Date."]
    },

    session: { currentUserId: 3 },
  }
}
```
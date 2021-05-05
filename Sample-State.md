```js
{
  entities: {
       users: {
       		15: {
       		      id: 15,
       		      email: "beds@house.com",
       		      firstName: "Bob",
       		      lastName: "Housington",
       		      birthdate: 06-06-1966,
       		      createdAt: 04-04-2021
       		},
       		19: {
       		     id: 19,
       		     email: "sleep@myhouse.com",
       		     firstName: "Patty",
       		     lastName: "O'Furniture",
       		     birthdate: 07-25-1969,
       		     createdAt: 02-04-2019
       		},
        }
      listings: {
              1: {
                id: 1,
                title: "The Housingtons Pad",
                price: 75,
                guests: 4,
                description: "A great place to chillax",
                bedrooms: 3,
                listingImg: "thelisting.png",
                longitude: 40.730610,
                latitude: -73.935242,
                hostId: 1
            },
            2: {
                id: 2,
                title: "The chillest house",
                price: 40,
                guests: 6,
                description: "A great place to freeze and chill",
                bedrooms: 4,
                listingImg: "housepic.png",
                longitude: 69.6354163,
                latitude: -42.1736914,
                hostId: 2
            },
        }
    bookings: {
    	    1: {
    	       id: 1,
    	       checkIn: 10-10-2022,
    	       checkOut: 10-17-2022,
    	       guestId: 15,
    	       listingId: 2
    	    },
    	     2: {
    	       id: 2,
    	       checkIn: 12-10-2022,
    	       checkOut: 12-17-2022,
    	       guestId: 19,
    	       listingId: 1
    	    },
      }
	},

  ui: {
  	modal: "signup"
  },
  session: {
  	     currentUserId: 15
  },
  errors: {
   	    login: ["Something went wrong, check username and password and try again"],
            listingForm: ["Wasn't able to post the listing, check your info and try again!"]
   	    bookingForm: ["Couldn't book that for you, try again"]

  }
}
```
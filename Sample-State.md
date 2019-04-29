```javascript
{
  entities: {
    users: {
        1: {
            id: 1,
            email: 'tblarel@gmail.com',
            fname: 'Tristan',
            lname: 'Blarel',
            imgUrl: 'http://host.com/img/users/1'
        },
        2: {
            id: 2,
            email: 'elliot@appacademy.io',
            fname: 'Elliot',
            lname: 'Humphrey',
            imgUrl: 'http://host.com/img/users/2'
        }
    },
    spots: {
        1: {
            id: 1,
            title: 'Calm Cabin', 
            type: 'House',
            description: 'Quaint Forrest Cabin',
            city: 'Aspen',
            lat: 60.30,
            long: -57.20,
            price: 95,
            numGuests: 4,   
            numBeds: 2,
            numBedrooms: 2,
            avgRating: 4.5
        },
        2: {
            id: 2,
            title: 'Quaint Lodge',   
            type: 'House',
            description: 'Historic ski lodge steps from the slopes!',
            city: 'Aspen',
            lat: 60.70,
            long: -57.40,        
            price: 140,
            numGuests: 8,   
            numBeds: 4,
            numBedrooms: 3,
            avgRating: 4.7
        }
    },
    spotFeatures: {      
        1: {
            id: 1,
            spotId: 1,
            featureIds: [1,2,4]
        },
        2: {
            id: 2,
            spotId: 2,
            featureIds: [3,4,5]
        },

    features: {      
        1: {
            id: 1,
            name: 'WiFi',
            imgUrl: 'http://host.com/img/amenities/1'
        },
        2: {
            id: 2,
            name: 'Parking'
            imgUrl: 'http: //host.com/img/amenities/2'
        },
        3: {
            id: 3,
            name: 'Kitchen'
            imgUrl: 'http://host.com/img/amenities/3'
        },
        4: {
            id: 4,
            name: 'Laundry'
            imgUrl: 'http://host.com/img/amenities/4'
        },
        5: {
            id: 5,
            name: 'TV'
            imgUrl: 'http://host.com/img/amenities/5'
        }  
    },
    rentals: {
        1: {
            id: 1,
            hostId: 1,
            guestId: 2,
            spotId: 2,
            start: '2019-04-25T09:00:00+00:00',
            end: '2019-05-1T9:00:00+00:00',
            numGuests: 4
            },
        2: {
            id: 2,
            hostId: 2,
            guestId: 1,
            spotId: 1,
            start: '2019-04-25T09: 00: 00+00: 00',
            end: '2019-05-1T9: 00: 00+00: 00',
            numGuests: 6
        }
    },
    reviews: {
        1: {
            id: 1,
            spotId: 2,
            guestId: 1,
            body: 'Great home!',
            rating: 4
        },
        2: {
            id: 2,
            spotId: 1,
            guestId: 2,
            body: 'Fake News',
            rating: 1
        }
    },
    images: {      
      128: {
        id: 2,
        spot_id: 1,
        imgUrl: 'http://host.com/img/spots/2'
      },
      287: {
        id: 3,
        spot_id: 2,
        imgUrl: 'http://host.com/img/spots/3'
      }
    }
  },
  ui: {
    loading: true/false
    }
  },
  errors: {
    auth: [invalid email/password],
    rental: [please select a check-in date, please select a check-out date],
    reviews: [reviews need a rating and review text]
  },
  session: {
    currentUser: 1
  }
}
```
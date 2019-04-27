```javascript
{
  entities: {
    users: {
        1: {
            id: 1,
            email: 'tblarel@gmail.com',
            fname: 'Tristan',
            lname: 'Blarel',
            img_url: 'http://host.com/img/users/1'
        },
        2: {
            id: 2,
            email: 'elliot@appacademy.io',
            fname: 'Elliot',
            lname: 'Humphrey',
            img_url: 'http://host.com/img/users/2'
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
            num_guests: 4,   
            num_beds: 2,
            num_bedrooms: 2,
            avg_rating: 4.5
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
            num_guests: 8,   
            num_beds: 4,
            num_bedrooms: 3,
            avg_rating: 4.7
        }
    },
    features: {      
        1: {
            id: 1,
            name: 'WiFi',
            img_url: 'http://host.com/img/amenities/1'
        },
        2: {
            id: 2,
            name: 'Parking'
            img_url: 'http: //host.com/img/amenities/2'
        },
        3: {
            id: 2,
            name: 'Kitchen'
            img_url: 'http://host.com/img/amenities/3'
        },
        4: {
            id: 3,
            name: 'Laundry'
            img_url: 'http://host.com/img/amenities/4'
        },
        5: {
            id: 4,
            name: 'TV'
            img_url: 'http://host.com/img/amenities/5'
        }  
    },
    rentals: {
        1: {
            id: 1,
            host_id: 1,
            guest_id: 2,
            spot_id: 2,
            start: '2019-04-25T09:00:00+00:00',
            end: '2019-05-1T9:00:00+00:00',
            num_guests: 4
            },
        2: {
            id: 2,
            host_id: 2,
            guest_id: 1,
            spot_id: 1,
            start: '2019-04-25T09: 00: 00+00: 00',
            end: '2019-05-1T9: 00: 00+00: 00',
            num_guests: 6
        }
    },
    reviews: {
        1: {
            id: 1,
            spot_id: 2,
            guest_id: 1,
            body: 'Great home!',
            rating: 4
        },
        2: {
            id: 2,
            spot_id: 1,
            guest_id: 2,
            body: 'Fake News',
            rating: 1
        }
    },
    images: {      
      128: {
        id: 2,
        spot_id: 1,
        img_url: 'http://host.com/img/spots/2'
      },
      287: {
        id: 3,
        spot_id: 2,
        img_url: 'http://host.com/img/spots/3'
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
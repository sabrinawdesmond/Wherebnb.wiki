{
  entities: {
    users: {
      1: {
        id: 1,
        email: fake@email.com,
        username: faker,
        first_name: Bob,
        last_name: Smith
      },
      2: {
        id: 2,
        email: fake2@email.com,
        username: fake2,
        first_name: Bobbi,
        last_name: Smith
      }
    },
    listings : {
      1: {
        id: 1,
        host_id: 1,
        title: 'Paradise Found',
        description: 'Heaven on Earth',
        address: '111 8th Ave',
        city: 'New York',
        country: 'USA',
        price: 100,
        num_beds: 2,
        num_rooms: 2,
        num_bathrooms: 1
      },
      2: {
        id: 2,
        host_id: 2,
        title: 'Snowy Views',
        description: 'Views of Lake Tahoe',
        address: '9057 Manzanita Drive',
        city: 'Truckee',
        country: 'USA',
        price: 100,
        num_beds: 6,
        num_rooms: 3,
        num_bathrooms: 2
      }
    },
    reservations: {
      1: {
        id: 1,
        reserver_id: 1,
        listing_id: 1,
        check_in: 2023-05-05,
        check_out: 2023-05-10,
        num_guests: 2
      }
      2: {
        id: 2,
        reserver_id: 2,
        listing_id: 2,
        check_in: 2023-05-12,
        check_out: 2023-05-20,
        num_guests: 4
      }
    },
    reviews: {
      1: {
        id: 1,
        reviewer_id: 1,
        listing_id: 1,
        content: 'the stay was wonderful'
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  }
}
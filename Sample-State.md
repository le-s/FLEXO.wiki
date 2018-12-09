```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'sle@gmail.com',
        firstName: 'Steven',
        lastName: 'Le',
      },
      2: {
        id: 2,
        email: 'jdoe@gmail.com',
        firstName: 'John',
        lastName: 'Doe',
      }
    },
    cars: {
      1: {
        id: 1,
        owner_id: 1,
        year: 2000,
        make: 'Mazda',
        model: 'Miata',
        price: 50,
        description: 'Like a go kart',
        mpg: 20,
        fuel_type: 'Gas',
        #_of_doors: 2,
        #_of_seats: 2,
        bluetooth: false,
        auxiliary_input: true,
        heated_seats: false,
        gps: false,
        automatic_trans: false,
        usb_ports: true,
        backup_camera: false,
        mods: 'coilovers, roll bar, flares'
        address: '1 Something road',
        city: 'San Francisco',
        state: 'CA',
        zipcode: 94101
      }
    },
    rentals: {
      1: {
        id: 1,
        car_id: 1,
        renter_id: 2,
        reserve_date: 2018-12-18,
        return_date: 2018-12-20,
      }
    },
    reviews: {
      1: {
        id: 1,
        author_id: 2,
        cars_id: 1,
        body: 'It was kinda slow, but fun on turns',
        rating: 5
      }
    },
  },
  ui: {
  },
  errors: {
    login: ["Incorrect credentials"],
    rentalForm: ["Please check for valid dates"],
    reviewForm: ["Please fill in all fields"]
  },
  session: { currentUserId: 1 }
}
```
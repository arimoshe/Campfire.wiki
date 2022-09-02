### Sample State - Search Results Page


```js
{
  entities: {
    session: {
      username: "test",
      sessionToken:"34d8ch36sv3hd7ddfvfd3dsawv"
    }
    user: {
      firstName: "John",
      lastName: "Doe",
      response_rate: .92
      responseTime: "2 hours"
    }
    spots: {
      1: {
        id: 1,
        name: "Forest Campgrounds",
        ownerId:11 ,
        city: "Forest Falls",
        state: "CA",
        price: 55,
        longitude: 123.45678,
        latitude: -85.28476,
        acres: 3,
        lodging: true,
        RV: false,
        tents: true,
        highDemand: true,
        recommendedAvg: 0.97343,
        numberReviews: 122
      },
      2: {
        id: 2,
        name: "Lori's Ocean Haven",
        ownerId:25 ,
        city: "Bodega Bay",
        state: "CA",
        price: 80,
        longitude: 129.32415,
        latitude: -82.01285,
        acres: 6,
        lodging: false,
        RV: true,
        tents: false,
        highDemand: false,
        recommendedAvg: 0.93998,
        numberReviews: 94
      },
      3: {
        id: 3,
        name: "Tahoe Retreat",
        ownerId: 33,
        city: "Lake Tahoe",
        state: "NV",
        price: 45,
        longitude: 111.11111,
        latitude: -88.34867,
        acres: 1,
        lodging: true,
        RV: false,
        tents: false,
        highDemand: false,
        recommendedAvg: 0.98298,
        numberReviews: 33
      },
    }, 
    bookings:{

      1:{
        id:1, 
        customerId: 222,
        ownerId: 98,
        spot_id: 12,
        start_date: 2022-11-19 10:00:00,
        ene_date: 2022-11-23 10:00:00,
        guests: 3
      }
    },
    reviews: {
      1:{
        id:1,
        spot_id: 19,
        author_id: 218,
        recommended: true,
        body: "bla bla bla"
      }
    },
    actvities: {
      1: {
        id:1,
        name: "Fishing"
      }
    }
    spot_activities: {
      1: {
        id: 1,
        spot_id: 233,
        activity_id: 2
      }
    }
    features:{
      1: {
        id:1,
        name: "Redwoods"
      }
    }
    spot_features: {
      1: {
        id: 1,
        spot_id: 123,
        feature_id: 4
      }
    }

  },
  filters: {
    lodging: true,
    RV: true,
    tents: true,
    priceMax: 100,
    mapLongituteMin: 100.23456,
    mapLongituteMax: 145.98765,
    mapLatitudeMin: -90.23456,
    mapLatitudeMax: -60.38474,
    new: false,
    activities: {
      1: false,
      2: true,
      3: false,
      4: true,
      5: false
    },
    ameneties: {
      1: false,
      2: false,
      3: false,
      4: true,
      5: true
    },
    terrain: {
      1: false,
      2: false,
      3: false,
      4: true,
      5: false
    }
  },
  ui:{
    filtersModal: false,
    mobileFiltersView: false,
    mobileListView:true,
    mobileMapView:false,
  }
  errors: {
    login: ["Incorrect username/password combination"],
    results: ["No results found with the specified filters"]
  } 
  session: { currentUserId: 123 }
}
```
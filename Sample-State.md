```javascript 
    {
        entities: {
            users: {
                2: {
                    id: 2,
                    username: 'steve',
                }
            },
            toilets: {
                42: {
                    id: 42, 
                    lat: 37.23423,
                    lng: -121.345,
                    title: 'A great toilet',
                    creator_id: 5,
                }
            },
            comments: {
                creator_id: 12,
                body: 'I took a good poop, good lock too',
                rating: 1-5,
            }
        },
        session: {
            id: 3
        },
        ui: {
            maps: {
                border: (lat, lng),
                center: (lat, lng),
            }
        }
        errors: {
            session_errors: ["Must have stuff"]
        }
    }

```
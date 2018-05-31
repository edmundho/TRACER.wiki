# Sample State

```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        userName: 'spike',
        firstName: 'firstname',
        lastName: 'lastname',
        birthday: 'birthday',
        lastActivity_id: "route_id",
        profilePic: "url",
        routes: [
          1, 2, 3, 4
        ]
      },
      2: {
        id: 2,
        userName: 'jet',
        firstName: 'firstname',
        lastName: 'lastname',
        birthday: 'birthday',
        lastActivity_id: "route_id",
        profilePic: "url",
        routes: [
          5, 6
        ]
      },
      3: {
        id: 3,
        userName: 'ed',
        firstName: 'firstname',
        lastName: 'lastname',
        birthday: 'birthday',
        lastActivity_id: "route_id",
        profilePic: "url",
        routes: [
          7, 8
        ]
      }
    },
    routes: {
      1: {
        id: 1,
        user_id: 2,
        type: "bike",
        date: 2017,
        startTime: 1630,
        endTime: 1730,
        distance: 10000,
        elevation: 500,
        map: "url",
        photos: [
          1, 2, 3, 4
        ],
        comments: [
          1, 2, 3, 4
        ]
      },
      2: {
        id: 2,
        user_id: 1,
        type: "run",
        date: 2017,
        startTime: 1630,
        endTime: 1730,
        distance: 10000,
        elevation: 500,
        map: "url",
        photos: [
          8, 29, 7, 11
        ],
        comments: [
          5, 6, 8, 9
        ]
      }
    },
    photos: {
      1: {
        id: 1,
        url: "url",
        author_id: "id",
        route_id: "route_id"
      },
      2: {
        id: 2,
        url: "url",
        author_id: "id",
        route_id: "route_id"
      }
    },
    comments: {
      1: {
        id: 1,
        body: "comment body",
        author_id: "id",
        route_id: "route_id"
      },
      2: {
        id: 2,
        body: "comment body",
        author_id: "id",
        route_id: "route_id"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid combination"],
    activityForm: [""]
  },
  session: { id: 42 }
};
```
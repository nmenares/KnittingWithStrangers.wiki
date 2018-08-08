# Sample State

```js
{
  `entities`: {
    users: {
      1: {
        id: 1,
        username: "nataly",
        email: "nataly@nataly.com",
        phone: "16501231234",
        description: 'I am the best knitting socks'
      },
     
      2: {
        id: 2,
        username: "rodrigo",
        email: "rodrigo@rodrigo.com",
        phone: "16500980987",
        description: 'I love colorfull scarfs'
      }  
    },
    
    knittingTimes: {
      3: {
        id: 3,
        date: '2018:09:21',
        start_time: '6PM',
        end_time: '8PM',
        address1: '1069 Middlefield rd',
        address2: '',
        city: 'Palo Alto',
        state: 'CA',
        zip: 95674,
        lat: '', 
        lng: '', 
        area_id: 89,
        host_id: 7,
        description: 'The perfect time to talk while knitting'   
      },

      4: {
        id: 4,
        date: '2018:08:10',   
        start_time: '4PM',
        end_time: '6PM',
        address1: '85 Bush',
        address2: '543',      
        city: 'San Francisco',
        state: 'CA',
        zip: 98676,
        lat: '', 
        lng: '', 
        area_id: 9,
        host_id: 6,
        description: 'What about a new warm scarf?'     
      },

      9: {
        id: 9;
        date: '2018:10:22',
        start_time: '5PM',
        end_time: '6PM',
        address1: '1987 Monterey Ave',
        address2: '',      
        city: 'Chicago',
        state: 'OH',
        zip: 56589,
        lat: '', 
        lng: '', 
        area_id: 25,
        host_id: 1,
        description: 'Lets do some sweters'
      }
    },

    areas: {
      25: {
        id: 25,
        name: 'Chicago'
      },
     
      25: {
        id: 9,
        name: 'San Francisco BA'
      } 
    },

    knittingTimeEnrollments: {
      1: {
        id: 1,
        user_id: 2,
        knitting_time: 3
      },
     
      2: {
        id: 2,
        user_id: 1,
        knitting_time: 4
      } 
    }
  },

  `ui`: {
    loading: true/false
  },

  `errors`: {
    login: ["Incorrect username/password combination"],
    signup: ["username/email cannot be blank"],
    knittingtimejoinform: ["username/email cannot be blank"],
    hostform: ["All fields are needed"]
  },

  `session`: { currentUserId: 2 }
}
```

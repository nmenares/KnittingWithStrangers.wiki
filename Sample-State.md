# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "nataly",
        email: "nataly@nataly.com",
        phone: "16501231234",
        img_url: "https://www.rover.com/blog/wp-content/uploads/2017/06/corgi-flowers-960x540.jpg",
        knittingtimeIds: [4]
      },
     
      2: {
        id: 2,
        username: "rodrigo",
        email: "rodrigo@rodrigo.com",
        phone: "16500980987",
        img_url: "http://images.mentalfloss.com/sites/default/files/istock_000016651146_small.jpg",
        knittingtimeIds: [3, 9]
      }  
    },
    
    knittingtimes: {
      3: {
        id: 3;
        date: '2018-09-21',
        address: '1069 Middlefield rd., Palo Alto, CA 95300',
        city: 'Palo Alto',
        host_id: 7   
      },
      4: {
        id: 4;
        date: '2018:08:10:1800',
        address: '85 Bush st., San Francisco, CA 94976',
        city: 'San Francisco',
        host_id: 6    
      },
      9: {
        id: 9;
        date: '2018:10:22:1600',
        address: '1987 Monterey Ave., Chicago, OH 67589',
        city: 'Chicago',
        host_id: 1    
      }
    }  
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["username/email cannot be blank"],
    knittingtimejoinform: ["username/email cannot be blank"],
    hostform: ["All fields are needed"]
  },

  session: { currentUserId: 2 }
}
```

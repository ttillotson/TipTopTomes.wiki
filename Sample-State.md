## Sample State

```
{
  entities: {
    users: {
      5: {
        {
          id: 4,
          username: realreelname,
          email: reallyreall@fakeemailsRus.com,
          img_url: '/path/to/user/img',
          bookshelf: 45
      }
    },
    books: {
      55: {
        id: 55,
        title: 'The Journey',
        author: John Doe,
        description: 'A guy goes on a journey. Things happen.',
        ISBN: 7823607864325786,
        published: May 31, 1900,
        img_url: '/path/to/img'
      }
    },
    reviews:{
      32: {
        id: 32,
        author: 1,
        book: 5,
        body: 'This is the the most mediocre book in all the land.'
      }
    },
    bookshelves: {
      51: {
        id: 51,
        user: 31,
        books: [
          23,
          98,
          42,
          60
        ]
      }
    }
  },
  ui: {

  },
  errors: {
    session: ["Incorrect username/password combination"]
  },
  session: {
    currentUser: {
      1: {
        id: 1,
        username: realfakename,
        email: fakeemail@fakeemailsareus.com,
        img_url: '/path/to/user/img',
        bookshelf: 1
      }
    }
  }
}
```

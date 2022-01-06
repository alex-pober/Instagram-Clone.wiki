# Example Redux State

```javascript
{
   feed: {
      post_1: {
         id: 1,
         userId: 2,
         caption: "This is my picture",
         likes: 34,
         image_url: "https://...."
         comments: [comment{}, comment{}]
      },
      post_2: {
         id: 2,
         userId: 4,
         caption: "This is my not picture",
         likes: 3,
         image_url: "https://...."
         comments: [comment{}, comment{}]
      },
   },
   single_post: {
      post: {
         id: 1,
         userId: 2,
         caption: "This is my picture",
         likes: 34,
         image_url: "https://...."
         comments: [comment{}, comment{}]
      },
   },
   explore:{
      1: {
         id: 1,
         username: "Demo",
      },
      2: {
         id: 2,
         username: "Demo1",
      },
      3: {
         id: 3,
         username: "Demo2",
      },
   },
   session: {
      user: {
         id: 1,
         name: 'Demo'
      }
   },

}
```
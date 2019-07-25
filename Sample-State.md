`{`
  `entities: {`
    `users: {`
      `1: {`
        `id: 1,`
        `username: "jon doe",`
        `bio: "sample bio",`
        `phone: "9999999999",`
        `post_ids: [12, 54, 546, 785],`
        `profile_photo_id: 4,`
        `cover_photo_id: 90`
      `},`
      `2: {`
        `id: 2,`
        `username: "sally doe",`
        `bio: "sample bio",`
        `phone: "9999999999",`
        `post_ids: [12, 54, 546, 785],`
        `profile_photo_id: 6,`
        `cover_photo_id: 20`
      `},`
      `3: {`
        `id: 3,`
        `username: "jon moe",`
        `bio: "sample bio",`
        `phone: "9999999999",`
        `post_ids: [12, 54, 546, 75],`
        `profile_photo_id: 40,`
        `cover_photo_id: 6`
      `}`
    `},`
    `posts: {`
      `1: {`
        `id: 1,`
        `body: "hello world",`
        `location_url: "bearsears.org",`
        `comment_ids: [5,4,7,5],`
        `like_ids: [1,3,2,4]`
      `},`
      `2: {`
        `id: 2,`
        `body: "good morning sunshine",`
        `location_url: null,`
        `comment_ids: [5,4,7,5],`
        `like_ids: [1,3,4,5,6,2,4]`
      `},`
      `3: {`
        `id: 3,`
        `body: "look at this cheeseburger",`
        `location_url: null,`
        `comment_ids: [5,4,7,5],`
        `like_ids: [1,3,2,6,7,2,4]`
      `}`
    `},`
    `comments: {`
      `1: {`
        `id: 1,`
        `body: "this is cool",`
        `commenter_id: 3,`
        `parent_comment_id: null,`
        `commentable_type: "post",`
        `commentable_id: 65`
        `like_ids: [1,3,2,4]`
      `},`
      `2: {`
        `id: 1,`
        `body: "soooo lame",`
        `commenter_id: 5,`
        `parent_comment_id: 5,`
        `commentable_type: "comment",`
        `commentable_id: 2`
        `like_ids: [1,3,2,4]`
      `},`
      `3: {`
        `id: 1,`
        `body: "its aight",`
        `commenter_id: 7,`
        `parent_comment_id: null,`
        `commentable_type: "post",`
        `commentable_id: 89`
        `like_ids: [1,3,2,4]`
      `}`
    `},`
    `likes: {`
      `1: {`
        `id: 1,`
        `likable_type: "post",`
        `likable_id: 5,`
        `liker_id: 4`
      `},`
      `2: {`
        `id: 2,`
        `likable_type: "comment",`
        `likable_id: 3,`
        `liker_id: 7`
      `},`
      `3: {`
        `id: 3,`
        `likable_type: "post",`
        `likable_id: 3,`
        `liker_id: 5`
      `}`
    `},`

    `friendships: {`
      `1: {`
        `id: 1,`
        `requester_id: 2,`
        `requested_id: 4,`
        `status: "pending"`
      `},`
      `2: {`
        `id: 2,`
        `requester_id: 4,`
        `requested_id: 6,`
        `status: "accepted"`
      `},`
      `3: {`
        `id: 3,`
        `requester_id: 89,`
        `requested_id: 1,`
        `status: "denied"`
      `}`
    `}`
    `photos: {`
      `1: {`
        `id: 1,`
        `photoable_type: "post",`
        `photoable_id: 4,`
      `},`
      `2: {`
        `id: 2,`
        `photoable_type: "post",`
        `photoable_id: 89,`
      `},`
      `3: {`
        `id: 3,`
        `photoable_type: "user",`
        `photoable_id: 7,`
      `}`
    `}`
  `},`
  `ui: {`
    `loading: true/false`
  `},`
  `errors: {`
    `login: ["Incorrect username/password combination"],`
    `postForm: ["Post body cannot be blank"],`
  `},`
  `session: { currentUserId: 25 }`
`}`
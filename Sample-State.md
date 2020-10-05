- entities: {<br/>
  - users: {<br/>
 ```
  1: {
      id: 1,
      email: emailaddress@gmail.com,
     },
  2: {
      id: 2,
      email: demo@awesomeproject.com,
     },
  3: {
      id: 3,
      email: jondoe@gmail.com,
     },
```
}
  - videos: {
```
  1: {
      id: 1,
      owner_id: 1
      description: "squat video",
      category_id: 2,
      vid_link: "https://www.awesomeproject.com/video/fiwjeof13f",
      created_at: 202008041224,
      updated_at: 202008041224
     },
  2: {
      id: 2,
      owner_id: 2
      description: "bench video",
      category_id: 1,
      vid_link: "https://www.awesomeproject.com/video/fiwjeof13f",
      created_at: 202008041224,
      updated_at: 202008041224
     },
```
}
  - comment table {
```
  1: {
      id: 1,
      video_id: 2, 
      commenter_id: 1,
      created_at: 202008041224,
      updated_at: 202008041224
     },
  2: {
      id: 2,
      video_id: 2, 
      commenter_id: 1,
      created_at: 202008041224,
      updated_at: 202008041224
     },
```
}
  - comment {
```
  1: {
      id: 1,
      timestamp: {no clue what this will look like}
      description: "Back Straight",
      created_at: 202008041224,
      updated_at: 202008085486,
     }
  2: {
      id: 2,
      timestamp: {no clue what this will look like}
      description: "Shoulders level",
      created_at: 202008041224,
      updated_at: 202008085486,
     }
```
}

  - sessions {
```
  1: {
      id: 1,
      email: demo@moneypit.com,
      username: DemoAccount,
      created_at: 202008041224,
     },
  2: {
      id: 2,
      email: jondoe@gmail.com,
      username: Jonny
      created_at: 202008041224, 
}
```
}
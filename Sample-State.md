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
  - projects: {
```
  1: {
      id: 1,
      owner_id: 1
      description: "New phone app for iPhone and Android based phones.",
      organization: "Two Guys and a Phone App",
      location: "Seattle, WA",
      category_id: 2,
      funding_goal: 40000
      launch_Date: 20200918,
      vid_link: https://www.youtube.com/video/fiwjeof13f
      created_at: 202008041224,
      updated_at: 202008041224
     },
  2: {
      id: 2,
      owner_id: 10
      description: "Compact washer and dryer for studio apartments.",
      organization: "Compact Stuff, Inc",
      location: "San Francisco, CA",
      category_id: 4,
      funding_goal: 150000
      launch_Date: 20200828,
      vid_link: https://www.youtube.com/video/washer328r98f
      created_at: 202008041224,
      updated_at: 202008041224
     },
  3: {
      id: 3,
      owner_id: 7
      description: "Portable speaker with inflatable bottom for pools.",
      organization: "Speakers On-The-Go",
      location: "New York, NY",
      category_id: 8,
      funding_goal: 250,000,
      launch_Date: 20201001,
      vid_link: https://www.youtube.com/video/fasdf2q38792
      created_at: 202008041224,
      updated_at: 202008041224
     },
```
}
  - pledges {
```
  1: {
      id: 1,
      project_id: 2, 
      backer_id: 1,
      reward_id: 10,
      pledge_amt: 40,
      funding_goal: 40000,
      pledge_date: 20200929,
      created_at: 202008041224,
      updated_at: 202008041224
     },
  2: {
      id: 2,
      project_id: 2, 
      backer_id: 1,
      reward_id: 10,
      pledge_amt: 60,
      funding_goal: 150000,
      pledge_date: 20201001,
      created_at: 202008041224,
      updated_at: 202008041224
     },
  3: {
      id: 3,
      project_id: 3, 
      backer_id: 2,
      reward_id: 20,
      pledge_amt: 40,
      funding_goal: 250000,
      pledge_date: 20200929,
      created_at: 202008041224,
      updated_at: 202008041224
     },
```
}
  - rewards {
```
  1: {
      id: 1,
      project_id: 1,
      min_donation: 40,
      title: "The App",
      picture: app_example.png,
      description: "Get the app for a discounted price with this pledge.",
      del_month: "February",
      del_year: "2021",
      created_at: 202008041224,
      updated_at: 202008085486,
     }
  2: {
      id: 2,
      project_id: 1,
      min_donation: 60,
      title: "Washer and Dryer",
      picture: washer_dryer.png,
      description: "Get the washer and dryer at a discounted price.",
      del_month: "April",
      del_year: "2021",
      created_at: 202008041224,
      updated_at: 202008085486,
     }
```
}
  - user_rewards {
```
  1: {
      id: 1,
      project_id: 1,
      user_id: 2,
     },
  2: {
      id: 2,
      project_id: 2,
      user_id: 3,
     },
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
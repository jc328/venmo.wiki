## Routes Reference
### Page/frontend Routes
| Method | URL | Desc. |
|:------:|:---:| :----:|
| GET | / | Landing page |
| GET | / | User Dashboard (if signed in) |
| GET | /signin | Sign in form |
| GET | /signup | Sign up form |
| GET | /about/product | about page|
| GET | /:username| user details and transaction history |
| GET | /transaction| show form to create a new transaction |


## API Reference

| Method | URL | Desc. |
|:------:|:---:| :----:|
| GET | /?feed=public | show feed of all transactions|
| GET | /?feed=friends | show feed of friends' transactions|
| GET | /?feed=public | show feed of users' transactions|
| POST | /channels/:serverId/:channelId/:id | send message to channel |
| POST | /signin | log user in to their account |
| POST | /signup | create user and sign them in |
| POST | /logout | log user out |
| POST | /transaction/pay | create new debit transaction|
| POST | /transaction/request | create new credit transaction|
| POST | /comment| create new comment|
| PATCH | /user/:id | Update user details |
| DELETE | /user/:id | Destroy user |
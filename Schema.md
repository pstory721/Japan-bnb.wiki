![](https://res.cloudinary.com/dveuedvvm/image/upload/v1637016158/Untitled_rhfix1.png)




# Code for Schema
```

Table users {
  id int [pk, increment] 
  userName varchar
  email varchar
  hashedPassword varchar
  created_at timestamp
  updated_at timestamp
}

Table bookings {
  id int [pk, increment]
  spotId int [ref: > spots.id]
  userId int [ref: > users.id]
  start_date datetime
  end_date datetime
  created_at timestamp
  updated_at timestamp
 }

Table spots {
 id int [pk, increment]
 userid int [ref: > users.id]
 address varchar
 city varchar
 state varchar
 country varchar
 lat decimal
 lng decimal
 name varchar 
 price decimal
 created_at timestamp
 updated_at timestamp
  
}
Table images {
  id int [pk, increment]
  spotId int [ref: > spots.id] 
  created_at timestamp
  updated_at timestamp
}
Table Reviews{
  id int [pk, increment]
  userId int [ref: > users.id]
  spotId int [ref: > spots.id]
  review text 
  created_at timestamp
  updated_at timestamp
}

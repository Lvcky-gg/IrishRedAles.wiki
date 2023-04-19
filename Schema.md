![image](https://user-images.githubusercontent.com/94711072/232951073-edf252c8-da9b-47fc-884c-f720d4a2f218.png)
[![Schema](https://dbdiagram.io/d/643f4e7b6b31947051d2def1)
```
table user {
  id int
  firstName string
  lastName string
  userName string
  email string
  password string
  createdAt timestamp
  updatedAt timestamp
}
table brewery {
  id int
  ownerId int
  name string
  description string
  addressLineOne string
  zip string
  state string
  country string
  rating int
  createdAt timestamp
  updatedAt timestamp
}
table review {
  id int
  ownerId int
  breweryId int
  rating int
  description string
  createdAt timestamp
  updatedAt timestamp
}
table reviewLike {
  id int
  userId int
  reviewId int
  createdAt timestamp
  updatedAt timestamp
}
table breweryLike {
  id int
  userId int
  breweryId int
  createdAt timestamp
  updatedAt timestamp
}

Ref:user.id <> brewery.ownerId
Ref: brewery.id < review.breweryId
Ref:breweryLike.breweryId > brewery.id
Ref: reviewLike.reviewId > review.id
Ref:reviewLike.userId > user.id
Ref:breweryLike.userId > user.id
Ref: review.ownerId > user.id
```
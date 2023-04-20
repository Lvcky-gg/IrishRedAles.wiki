![image](https://user-images.githubusercontent.com/94711072/232952485-41e63190-4758-48f8-8763-ebd4767c187f.png)
https://dbdiagram.io/d/643f4e7b6b31947051d2def1
```
table user {
  id int
  firstName varchar
  lastName varchar
  userName varchar
  email varchar
  password varchar
  createdAt timestamp
  updatedAt timestamp
}
table brewery {
  id int
  ownerId int
  name varchar
  description varchar
  addressLineOne varchar
  zip varchar
  state varchar
  country varchar
  lat decimal
  lng decimal
  rating int
  createdAt timestamp
  updatedAt timestamp
}
table review {
  id int
  ownerId int
  breweryId int
  rating int
  description varchar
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
Welcome to the holds-nodejs wiki!

# Query Examples

## Get All Wishlists
```
{
  wishlists{
    id,
    opportunitySFID,
    createdAt
  }
}
```

## Get a Wishlist based on an ID
```
{
  wishlist(id: "2"){
    id,
    opportunitySFID,
    createdAt
  }
}
```

## Mutation: Create a new wishlist
```
mutation {
  createWishlist(opportunitySFID: "98765") {
    id
    opportunitySFID
  }
}
```

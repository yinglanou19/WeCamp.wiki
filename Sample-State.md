```javascript
{
  entities:{
     user:{
          1:{
              id:1,
              username:"smith123",
              img_url:"./profile/img1.jpg",
          },
          2:{ 
              id:2,
              username:"krafter",
              img_url:"./profile/img2.jpg",
          }
     }
     listings:{
          3:{
             id:3 ,
             hostId:1,
             title:"The Nook in a Redwood Mountain",
             description:"This is a sub-rural, off-grid mountain experience",
             long: 19.4566,
             lat:23.9481,
             address:"123 Pacific Rd, Hideaway Mountain, CA 94101",
             dailyPrice:78,
             maxCapacity:4,
             hasWifi:true,
             petFriendly:true,
             isCamping:true
          }
     }
     bookings:{
          4:{
             id:4,
             guestId:2,
             listingId:3,
             checkIn: "03/03/2019",
             checkOut: "03/06/2019",
             numGuests: 3
          },
          5:{
             id:5,
             guestId:8,
             listingId:11,
             checkIn: "04/01/2019",
             checkOut: "04/02/2019",
             numGuests: 2
          }
     }
     reviews:{
           6:{
              id:6,
              authorId:1,
              listingId:11,
              body:"The place is a very cozy spot!"
           },
           7:{
              id:7,
              authorId:2,
              listingId:19,
              body:"I really enjoyed my stay!"
           }
     }
   }
   errors: {
      login: ["Invalid credentials"],
      bookings: ["Check out date cannot be earlier than check in date"]
  }
  session:{
       currentUserId: 1 
  }
}
```
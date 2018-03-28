## Functional Component Hierarchy

+ `Root`
  + `App`
    + `NavBar`
    + `Main`
    + `Footer`
---
## NavBar

+ `NavBar`
  + Components: 
    + `SessionButtonsContainer` & `SessionButtons`
      + State: `session`

---
## Main 
  ### `Home`/`Splash`
   + Components:
     + `UpdateFeedContainer` & `UpdateFeedItems`
       + State: `TBD`

     + `SiteSpecificContainer` & `SiteSpecificItems`
       + State: `none`
       + Examples: 2018 Reading Challenge, Blog Articles, Recommendations

     + `UserSpecificContainer` & `UserSpecificItems`
       + State: `users`
       + Examples: Want to Read, Currently Reading

     + `AdvertisementContainer` & `AdvertisementItems`
       + State: `none`
       + 2 sizes: 
         + Long flat under nav: 970 x 66px
         + Box size on right sidebar: 300 * 250px

  ### `Profile`/`Bookshelves`
   + Components:
     + `ReviewedBooksIndexContainer` & `ReviewedBooksIndex`
       + State: `user`, `book`

     + `Page Header`

     + `Sidebar`
       + Contains: Your Reading Activity, Add Books, Tools

     + `AdvertisementContainer` & `AdvertisementItems`
       + Container Size: 165 * 590
       + 2 ads with heading and small footer; SponsoredBooks

     + Footer
       + ReviewListNav: books per page selector, sort, ASC/DESC view, next page

   ### `Books`
   + Components: 
     + `BookContainer` & `BookItem`
       + State: `book`

     + `User Container`
       + State: `user`
       + Contains: My Activity and Friend Reviews

     + `Recommended Books`
       + State: `book`

     + `AdvertisementContainer` & `AdvertisementItems`
       + State: `none`
       + Box size on right sidebar: 300 * 250px
       + 2 ads with heading and small footer; SponsoredBooks

     + `BookTriviaContainer`
       + State: `book`
       + Contains: Book quotes, single quiz question; probably break into separate items

     + `ReviewIndexContainer` & `ReviewIndexItems`
       + State: `book`

---
## Footer 
  + Components:
    + `FooterNavContainer` & `FooterNavItems`

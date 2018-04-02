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
    + `SiteLinksIndex` & `SiteLinkButtons`
      + State `none`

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

#### Logged In Splash Wireframe
![alt text](https://i.imgur.com/sVZ4DUL.png)
   + Route: `/home`

#### Logged Out Splash Wireframe
![Imgur](https://i.imgur.com/XH5muxv.png)
   + Route: `/`

  ### `Profile`/`Bookshelves`
   + Components:
     + `ReviewedBooksIndexContainer` & `ReviewedBooksIndex`
     + ReviewListNav: books per page selector, sort, ASC/DESC view, next page
       + State: `user`, `book`

     + `Page Header`

     + `Sidebar`
       + Contains: Your Reading Activity, Add Books, Tools

     + `AdvertisementContainer` & `AdvertisementItems`
       + Container Size: 165 * 590
       + 2 ads with heading and small footer; SponsoredBooks

     + Footer

#### Bookshelf Wireframe
![alt text](https://i.imgur.com/84hUCmv.png)
   + Route: `/bookshelf/:userId`


   ### `Books`
   + Components: 
     + `BookContainer`
       + State: `book`
       + Components: 
         + `BookItem`
           + State: `book`
         + `User Container`
           + State: `user`
           + Contains: My Activity and Friend Reviews
         + `ReviewIndex` & `ReviewIndexItems`
           + State: `book`
         
     + SideBar: Organization for different Containers
       + `Recommended Books`
         + State: `book`

       + `AdvertisementContainer` & `AdvertisementItems`
         + State: `none`
         + Box size on right sidebar: 300 * 250px
         + 2 ads with heading and small footer; SponsoredBooks

       + `BookTriviaContainer`
         + State: `book`
         + Contains: Book quotes, single quiz question; probably break into separate items

#### Book Wireframe
![alt text](https://i.imgur.com/iLUcLvE.png)
   + Route: `/books/:id`

#### Books Index Wireframe 
![alt text](https://i.imgur.com/6KUXYyt.png)
   + Route: `/books`
---
## Footer 
  + Components:
    + `FooterNavContainer` & `FooterNavItems`

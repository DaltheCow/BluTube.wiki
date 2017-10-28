# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `SideBar`
    + `VideoShowPage`
    + `VideoIndexPage`
    + `ChannelPage`

## NavBar
+ `NavBar`
  + Components:
    + `SearchBar`
    + `UploadButton`
    + `SessionButtonsContainer` + `SessionButtons`
      + State: `session`
## SideBar
+ `SideBar`
  + Components:
    + `PageLink`
      + `PageLinkItem`
    + `SubscriptionIndex`
      + `SubscriptionIndexItem`
        + `Channel Logo`
        + `Channel Name`
        + State: `subscriptions`
## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`
## Upload
+ `UploadFormContainer` + `UploadForm`
+ Route: `/#/login` and `/#/signup`
+ State: `errors.upload`

**Note:** All other components are rendered inside of `MainPage`

## Videos
+ `VideoIndexContainer` + `VideoIndex`
  + Route: `/#/`
  + State: `videos`, `users`
  + Components:
      + `VideoIndexItem`
        + State: `videos[:id]`, `users[:id]`, `ui`

+ `ChannelIndexContainer` + `VideoIndex`
  + Route: `/#/users/:userId`
  + State: `videos`, `users`
  + Components:
    + `VideoIndexItem`
      + State: `videos[:id]`, `users[:id]`, `ui`

+ `VideoShowContainer` + `VideoShow`
  + Route: `/#/videos/:videoId`
  + State: `videos`, `videos[:id]`, `users`, `comments`, `replies`, `ui`
  + Components:
    + `CommentIndex`
    + State: `comments`, `replies`, `users`,
      + `CommentIndexItem`
        + State: `comments[:id]`, `replies`, `users[:id]`
        + `RepliesIndex`
          + State: `replies`, `users`
          + Components:
            + `RepliesIndexItem`
              + State: `replies[:id]`, `users[:id]`
    + `RelatedVideoIndex`
      + State: `videos`, `users`
      + `RelatedVideoItem`
        + State: `videos[:id]`, `users[:id]`
+ `VideoSearchContainer` + `VideoSearch`
  + Route: `/#/videos?=SEARCH+TERM`
  + State: `videos`, `users`
  + Components:
    + `VideoIndexItem`
      + State: `videos[:id]`, `users[:id]`, `ui`

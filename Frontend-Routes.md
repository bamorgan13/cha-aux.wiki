## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + (route components)

The following routes, defined in `App`, will render corresponding components.

+ `/`
  + `SplashNav`
  + `Splash`
  + `SplashFooter`
+ `/login`
  + `SessionForm`
+ `/register`
  + `SessionForm`
+ `/servers/:serverId/channels/:channelId`
  + `ServerNav`
    + `ServerNavItem`
  + `ChannelNav`
  + `ChannelIndex`
    + `ChannelIndexItem`
  + `ProfileComponent`
  + `PostIndex`
    + `PostIndexItem`
    + `PostForm`
  + `FriendIndex`
    + `FriendIndexItem`
+ `/server-discovery`
  + `ServerIndex`
    + `ServerIndexItem`
  + `SearchForm`
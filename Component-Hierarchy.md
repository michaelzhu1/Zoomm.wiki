Component Hierarchy   

Functional Component Hierarchy
* Root
    - App
      + NavBar
      + HomeContent
      + SideProfile
      + FeedContent

## NavBar 
> 
* `NavBar`
    - Components:
        + `SessionButtonContainer` + `SessionButtons`
             - State: `session`

## Session
> 
* `SessionFormContainer` + `SessionForm`
    - Route: `/#/login` and `/#/signup`
    - State: `errors.login`

## HomePhotos
> 
* `HomePhotoContainer`
    - Route: `/#/home`
    - State: `entities.player`


## FeedPhoto
>
* `FeedPhotoContainer`
    - Route: `/#/feed`
    - State: `entities.photos`
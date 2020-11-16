
## Splash Page
  * /
    - Header with search bar 
    - Splash 
    - Navigation bar on bottom

## Session
  * _/login_
    - **SessionForm**
      - Page to allow existing users to log in
  * _/signup_
    - **SessionForm**
      - Page to allow new users to sign up 

## Photos
  * _/photos/_
    - **PhotosIndex**
      - Page to shows all photos on website, the explore page
  * _/photos/:photo_id_
    - **PhotoPage**
      - Page to that displays the photo with the matching index
  * _/photos/:photo_id/edit_
    - **PhotoEditForm**
      - Page to where to edit the photo with the matching index
  * _/upload_
    - **UploadForm**
      - Page where user Uploads a photo

## Albums
  * _/users/:user_id/albums_
    - **AlbumsIndex**
      - Page to show all user's many albums
  * _/albums/:album_id_
    - **AlbumPage**
      - Page to that displays the photo album with the matching index
  * _/albums/:album_id/edit_
    - **AlbumEditForm**
      - Page to where to edit the photo album with the matching index

## Tags
  * _/tags/:tag_id_
    - **PhotosIndex**
      - Page to view all photos with the matching tag index
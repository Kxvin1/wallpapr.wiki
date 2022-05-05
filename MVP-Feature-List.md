# List of features needed for the minimum viable product (MVP)

## 1. New account creation, log in, log out, and demo login
- Users can sign up, log in, and log out
- Users can use a demo log in to try the site
- Logged-in users are redirected to the Discover page
- Logged out users are redirected to the Splash page
  - Users that aren't logged in can only access the Splash page that contains the Login/Sign up features

## 2. Images (Full CRUD with sitewide upload functionality)
- User can create and read all of the wallpaper images that have been posted on the app
  - Read (view) each image from the Discover page links to the corresponding user that uploaded them
- User can also do all of the following:
  - Create: Upload an image (from anywhere on the site)
  - Update an image's tags from their Portfolio page
  - Delete an image from their Portfolio page

## 3. Profile Page (Read)
- Users can:
  - View their own profile
  - View other users' profiles

## 4. Comments (CRD via Profile Page)
- Users can:
  - Read (get/view) all comments on any user's profile page (including their own)
  - Create (add) a comment on another user's profile, or their own profile if they wrote it
  - Delete a comment they have made on another user's profile, or their own profile if they wrote it

## 5. Uploads Page (Read)
- Users can:
  - View their Uploads page containing everything they've uploaded on the site
  - View other Users' Uploads page containing everything that User has uploaded on the site


# Bonus

## Completed Bonuses:
### - AWS Upload
  - AWS Upload for Image Modal
### - Additions to Profile Page:
  - User can:
    - View Images they have uploaded on their profile page 
### - Search:
  - Search for images by tags


***

## Incomplete Bonuses:
### - Replace Alert and Error Messages with React Toastify (for errors and successful/failed actions)
  - https://npm.io/package/react-toastify
  - Add Comment Modal
  - Delete Comment Modal
  - Image Upload Modal
  - Image Edit Modal
  - Image Delete Modal
### - Favorites Page:
  - Users can 'favorite' images and they will be able to view all their Favorites on a specific page
### - Additions to Profile Page:
  - User can:
    - Add/Remove Posts (image uploads) they have added on their profile
### - Additions to Comments:
  - User can:
    - Edit comments they have previously posted
### - Search:
  - User can filter their search further:
    - By resolution
    - By number of favorites 
    - By newest/oldest
### - Follows:
  - Users can follow other Users
### - Albums:
  - Each user can Create/Read/Update/Delete an album
  - Each user can either have 0, 1, or many albums on their profile page



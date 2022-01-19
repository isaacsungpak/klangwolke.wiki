## Login & Sign Up

As an unauthenticated user, I want to be able to register for an account.
- In the navbar, a link directs the user to the login page to enter their credentials
- In the navbar, a link directs the user to the sign up page to sign up for the website if they do not have an account.
- A demo link on the login page will log the user in as the demo user to experience the site without registering.


As an authenticated user, I want to be able to log out of my account.
- A log out button appears in a dropdown in a profile button in the navbar.

## Songs

As a user, I want to browse songs uploaded by the site's registered users.
- The home page will display recently uploaded songs, and, if the user is logged in, recently liked songs.
- A user page that displays all songs uploaded by a given user.


As a user, I want to upload songs.
- A "Upload" button appears next to the profile button in the navbar


As a user, I want to update the details of my songs.
- An edit button appears on the song's page if the authenticated user is the uploader.
- The edit button directs the user to a page displaying form fields to update the song details.


As a user, I want to delete songs that I uploaded to Klangvolke.
- A "Delete" button appears on the song's page if the authenticated user is the uploader.
- A confirmation modal appears to confirm the deletion.

## Likes

As an authenticated user, I want to "like" songs.
- A "like" icon appears on the song's artwork on hover or on the song's page.
- Clicking the icon adds the song to the user's liked songs.

As an authenticated user, I want to see my liked songs.
- A "Liked" option appears in the profile dropdown.
- Clicking it directs the user to a liked songs page, where the user can view their liked songs.

As an authenticated user, I want to "like" songs.
- The aforementioned "like" icon also doubles as an unlike button.
- The song can also be unliked via the song's page.

## Comments

As a user, I want to view comments for songs on the website so that I can know how other users feel about it.
- Comments are displayed under the song's details on the song's page.


As an authenticated user, I want to leave a comment on a song so that other users know my opinions on the song.
- A "Post Comment" button appears allowing the user to submit their comment.
- This feature is not functional if the song's uploader is the current user.


As an authenticated user, I want to edit comment(s) that I left on a given song.
- An edit icon appears next to the user's comment(s).
- When the button is clicked, a modal appears with a textarea pre-filled allowing the user to update their comment.


As an authenticated user, I want to delete my comment so that it no longer appears on the song's page.
- A delete icon appears next to the user's comment(s).
- When the button is clicked, a modal appears confirming the deletion of the comment.

## Playlists 

As an authenticated user, I want to create playlists and add songs to them so that I can organize my favorite songs.
- A playlist icon appears on the song's artwork and the song's page
- When clicked, a modal appears, prompting the user to select a playlist for the song.
- The user can also opt to create a new playlist, via the modal.


As an authenticated user, I want to see my playlists.
- A "Playlist" option appears in the profile dropdown.
- Clicking it directs the user to a playlist page, where the user can view their playlists.
- Clicking a playlist directs the user to a specified playlist page that lists the songs in the playlist, ordered by date/time added.


As an authenticated user, I want to be able to remove songs from a playlist.
- A delete button appears on the specified playlist page, next to each song.

## Search

As a user, I want to search for songs on the website so that I can find what I want more easily.
- A search bar is in the navbar
- When the search is performed, the user is directed to the songs list page displays all results that matched the search key.
- The songs list page will display songs matching a provided search key, ordered by upload date or like count.

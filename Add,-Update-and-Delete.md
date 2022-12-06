# Add Users
The add user function in the Main.kt reads the information into the new user object that the user wants to add. The add user function in the API then adds a new user.

# Add Posts
The user is prompted to pick a user account via id number to add posts to. The add posts function in the Main.kt reads the information into the new post object that the user wants to add. The add notes function in the User model then adds the new post to a mutable set of posts.

# Add Utilities
isValidPhotoName
The main.kt Add Posts function uses "readValidPhotoName" for the photo-name variable. Users are given a range of options for the photo-name [Travel","Event", "Work","School","Party","Adventure] if they enter an option outside this range the console returns "Please Pick from the list".

readValidCount(s)
The main.kt Add Users and Add Posts functions use "readValidCount" functions to read the integers being entered for the following, follower, number of likes and number of comments variables. This utilises the validRange functions and the user can only input a number within those ranges. The range for the following and follower variables is 1- 5000 and the range for likes and comments is 1-500. There are valid reentry messages for if a user enters the wrong number.

# Update Users
The update user function in the main.kt reads the new information that the user wants to update the account with. In the API the function then updates the user with the new info.

# Update Posts
In the API the function then updates the note with the new info.

The user is prompted to pick a user account via id number to update its posts. The update posts function in the main.kt reads the new information that the user wants to update the post with. The update posts function in the User model then changes the post to include the new information in the mutable set of posts. You may notice that not all the variables update but that was done on purpose as I only wanted the Photo-name and Caption variables to be updatable.

# Delete Users
In the main.kt, the delete users function reads index number of the account the user wants to delete, the function in the API then deletes it.

# Delete Posts
The user is prompted to pick a user account via id number to delete its posts. In the main.kt, the delete post function reads index number of the post the user wants to delete, the function in the User model then deletes it.
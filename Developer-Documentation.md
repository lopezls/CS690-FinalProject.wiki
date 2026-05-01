# 🍃 Tech
* .NET
* C#
* Json 
* Git

# 📖 Overview
This console based app uses .NET, C#, and Json. It allows the user to keep track of books they are reading. The user can add a book, tag a book, view collection, and search the collection by title, author, genre, tag. 

# 🍃 Book Data Structure
Each book has four items of information that can be stored in the Json file. Some are optional where indicated:
<br>
`Title:`
<br>
`Author:`
<br>
`Genre(optional):`
<br>
`Tag(optional):`
<br>
`Rating(optional):`
<br>

# 📖 Json File
The books once added in the collection using menu option [1] are saved in the Json file. By default the are saved in alphabetical order:
<br>
 `books.Sort((a, b) => string.Compare(a.Title, b.Title));`
<br>

This allows that when a user views their collection it will also default to alphabetical order

# 🍃Class Responsibilities
`AddBook.cs:` Responsible for getting data from user (Title, Author, Genre, Tag) 
<br>
`Book.cs:` Defines what data defines a book (Title, Author, Genre, Tag, Rating)
<br>
`BookFiles.cs:` Reads and writes the books for the Json file
<br>
`BookManager.cs:` manages the actions we can take with the books (add, delete, edit, etc)
<br>
`BookRating.cs:` Responsible for getting a rating from the user and adding it to a book
<br>
`DeleteBook.cs:` Removes a book entirely from the Json file permanently
<br>
`EditCollection.cs:` Allows a user to re-define the data for a book (Title, Author, Genre, Tag).
<br>
`SearchCollection.cs:` Allows a user to search collection by title, author, genre, or tag
<br>
`ViewCollection.cs:` Displays all books in collection in default alphabetical order with title, author, genre, tag and rating
<br>

# 📖 Testing
To run the tests to ensure program is working run commands below:
<br>
`cd /workspaces/CS690-FinalProject/FinalProjectHojas/Hojas.Tests`
<br>
`dotnet test`


# 🍃Run Program
To run the tests to ensure program is working run commands below:
<br>
`cd /workspaces/CS690-FinalProject/FinalProjectHojas/Hojas`
<br>
`dotnet run`

# 📖 To Make Changes
If you would like to suggest changes, please fork the repository and submit them for review so they can be reviewed before we commit to main branch. 

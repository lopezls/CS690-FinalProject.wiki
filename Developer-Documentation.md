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

# 📖 Json File
The books once added in the collection using menu option [1] are saved in the Json file. By default the are saved in alphabetical order:
<br>
 `books.Sort((a, b) => string.Compare(a.Title, b.Title));`
<br>

This allows that when a user views their collection it will also default to alphabetical order

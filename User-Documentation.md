# 🍃 Overview 📖
Hojas is a .NET console based app that allows the user to keep track of their books. Book title, author, genre are able to be saved and tags are able to be added. The user can view their collection of books and filter by author, genre, or tag(s).
# 📖 Why **Hojas** ?
Hojas translates to leaf 🍃  in Spanish, which is the same word used to refer to pages :)

## 🍃 How to get started
First you will need to run the application. In your terminal type `dotnet run`
   * Now you can get started by adding books to your collection. Without books in your collection "View Collection", "Search Collection", "Edit Collection" will serve no purpose.

You should see the following menu options, which means you are ready to get started:
`⭐Add New Book⭐,⭐View Collection⭐, ⭐Search Collection⭐,⭐Edit Collection⭐`

# 📖 Add a Book
 
1. From the main menu type in 1 into the terminal and press enter
2. You will be directed to add in your book information: Title, Author, Genre, Tag(s). You will need to enter a title and author but genre and tag are optional and can be left blank. You will see `💾 Your book has been added to your collection 💾.` when your book has successfully saved. 
  *For tag feel free to label the book accordingly to your preferences such as: favorite, re-read, TBR
3. Press any key to return to the main menu. Repeat the steps as needed to add more books.

# 🍃 View Collection
1. From the main menu type in 2
2. The console app will display a list of all the books you have added by default in alphabetical order. This will also display the genre and tag given to a book if they were assigned when the book was added.
3. Press any key to return to the main menu

# 📖 Search Collection
1. From the main menu type in 3
2. The console app will what you can search your collection by: title, author, genre, or tag. You can fill out as many or as little as you like to filter the collection by. Based on what you inputted it will return the books that match your filters. 
3. Press any key to return to the main menu

# 🍃 Edit Collection
1. From the main menu type in 4
2. The console app will ask you to enter the title of the book you wish to edit
3. It will then show you the current title and ask if you would like to add a new title, if do not wish to change the title you can press enter.
4. Repeat step 3 for the author, genre, and tag.
5. You will then receive the message `✅ Book updated successfully!`
6. Press any key to return to the main menu

# 📖 Delete Book
1. From the main menu type in 5
2. The console app will ask you to enter the title of the book you wish to delete
3. It will then show you the book that matches your search and also let you know the action cannot be undone.
4. You will then select yes or no to confirm your choice
5. If you select yes, you will then receive the message `👻 This book has been removed from your collection`. If no, the book will remain in your collection.
6. Press any key to return to the main menu

# 🍃 Rate a Book 
1. From the main menu type in 6
2. The console app will ask you to enter the title of the book you wish to add a rating for
3. It will then ask you to enter a whole number 1-5 for the rating
5. If you did not select a number 1-5 you will see `❌ Sorry please pick a whole number from 1 to 5.` 
6. Press any key to return to the main menu


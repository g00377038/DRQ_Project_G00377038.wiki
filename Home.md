Welcome to the DRQ_Project_G00377038 wiki!

# User Guide:

## Project Summary:
Create an application that can be used to help record and organize the books in a personal library. The application will allow a user to add books to a database and to easily view the contents of said database.

## Home Page:
The "Home" page of the application (http://localhost:4000/) displays the application's name. It also displays quotes on the topic of books and reading. The quote that is displayed is randomly chosen from an array and changes every time the "Home" page is reloaded. 

## Library Page:
The "Library" page (http://localhost:4000/library) is where the user can view and interact with the database. The page will display details about each book that exists in the database. The user can click on a book's "Edit" or "Delete" button to preform said actions on the book. There is also a button that will bring the user to the "Add Book" page.

## Add Book & Edit Book Pages:
The "Add Book" (http://localhost:4000/addBook) and "Edit Book" (http://localhost:4000/editBook/:id) pages are similar in appearance. Both pages will display a form for the user to enter details into and a button, with which, to submit the details to the database. Submitting details into the "Add Book" page's form will create a new book in the database using the entered details. Submitting details into the "Edit Book" page's form will edit the book, whose edit button was pressed, using the entered details.

## Calculator Page (unfinished):
The "Calculator" page (http://localhost:4000/calculator) will display a form in which the user can enter the number of pages in a book. The user can then choose their reading speed (beginner, average or fast). The "Calculator" page will then display an approximation of how long it may take the user to read the book.


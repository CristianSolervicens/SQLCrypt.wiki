# SQL Crypt

### Lightweight SQL Server Client for developers!
It's simple but Powerful for developers, it has some interesting features

* Store your most used scripts and store them in the "CommonTasks" folder, then you can execute them even with arguments (#argument#) just pressing Ctrl+i
* Navegate your Databases and objects and get their definition in the left pannel (Ctrl+j). You can look for the objects by name, you can find all tables containing a specific column name, stored procedures, functions, triggers by their internal (text) content. 
* Execute all the current script or just a selected part by pressing Ctrl+E
* You can edit comments (Ctrl+P) for all your database objects (and columns in the case of tables and views) in a simple and direct way through SQL Server "Extended Properties". Don't forget to use alter <object> instead DROP & CREATE or your comments will be lost.
* Good editing cappabillities through Scintilla.Net (thanks to [jacobslusser](https://github.com/jacobslusser/ScintillaNET) for his great job!)
>* Multiline editting
>* Replace Tabs with Spaces
>* Find & Replace
>* Braces and quotes autocompletion
>* Braces and quotes autocompletion arround a selection
>* Drag & Drop Table Names and Column Names
>* Show White Spaces
>* Trim Trailing Spaces
>* Autocomplete Keywords (extendable)
>* Sintax Highlight for SQL
>* Brace Matching (with colloring)


**NOTE:** Yoy can also download my project "DatabaseDictionary.NET" to create a Document (one per Database) in html format, there you can see all the comments (Extended Properties) you'd saved in your Databases, with a customizable logo.

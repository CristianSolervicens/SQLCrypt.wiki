# Welcome to the SQLCrypt wiki!

### Lightweight jet powerful SQL Server Client for developers!
It's simple but Powerful for developers, it has some interesting features

- **Store your most used scripts** and execute them easily. Store them in the "CommonTasks" folder with **.sqc** extension, then you can execute them even with arguments (#argument#) just pressing [Ctrl]+[i].

- **Navegate your Databases and objects** and get their definition in the left pannel ( Shortcut: [Ctrl] + [j] ). You can look for the objects by name, find all tables containing a specific column name, stored procedures, functions, triggers by their internal (text) content (Check the popup menu with Right-Click).

- **Execute** the current script or just a selection pressing [Ctrl]+[E]

- **Recent Files** The app remembers the last 15 opened files to find easily the scripts you're working with.

- The app remembers the last folder you're working in, and the last position and size of the main window.

- You can **Edit Database Objects Comments (and columns)** through SQL Server "Extended Properties" in a simple and direct way. Don't forget to use alter <object> instead DROP & CREATE or your comments will be lost.

- **Review your Tables Indexes** and Create or drop indexes through a simple assistant.

- **ResultSets:** Support multiple Result-Sets to grid, in the view Window you can navigate through the result-sets with [Ctrl]+[N] > **Next ResultSet** [Ctrl]+[P] > **Previous ResultSet** and save them to **Excel** (thanks to [EPPLUS](https://www.epplussoftware.com/)) or **Json format** (thanks to the famous [Newtonsoft](https://www.newtonsoft.com/json)).

- **Code Snippets:** (Shortcut: [Ctrl] + [.]) You can create your own Code Snippets (or just use mine) storing Them in the "Snippets" folder with placeholders like \<your_comment\> (names without spaces), and to complete them, press [F2] or [Ctrl] + [-] to select, then and drag & drop tables and column names (you can select many) from the left pannel to replace the placeholder.

- **Multiple Encoding Support** (Thanks to Ude.NetStandard !!) The oppened files will be saved with the same encoding. For new files utf-8 will be used.

- **Syntax Check** It applies on Selection or all Text - Shortcut: [Ctrl] + [Shift] + [C]

- **Reformat SQL** It applies on Selection or all Text - Shortcut: [Ctrl] + [Shift] + [F]

- Good editing cappabillities through Scintilla.Net (thanks to [desjarlais](https://github.com/desjarlais/Scintilla.NET) for his great job!)
  - Multiline editting ([Shift] + [Alt] + Arrow Keys  Or [Ctrl] + Mouse Click where you need to put a Cursor)
  - Replace Tabs with Spaces (menu)
  - Find & Replace (menu or F3)
  - Braces and quotes autocompletion (automatic)
  - Braces and quotes autocompletion arround a selection (automatic)
  - Drag & Drop Table Names and Column Names
  - Show White Spaces (menu)
  - Trim Trailing Spaces (menu)
  - Autocomplete Keywords (extendable, automatic)
  - Sintax Highlight for SQL (automatic)
  - Brace Matching (with colloring)
  - Trim Blanks in line [Ctrl] + [SpaceBar]
  - Split lines by Comma [Ctrl] + [,]
  - Recent Files List (limited to 15 files FIFO)   (**NEW)
  - Selected to Uppercase [Ctrl] + [Shift] + [U]
  - Selected to Lowercase [Ctrl] + [U]
  - Delete Line [Ctrl] + [L]
  - Close File or Clean Editor [Ctrl] + [K]


**NOTE:** Yoy can also download my project "DatabaseDictionary.NET" to create a Document (one per Database) in html format, there you can see all the comments (Extended Properties) you'd saved in your Databases, with a customizable logo.

## **Connect To your Database Server**  [Alt] + [c]
Click the "Green Plus Button" to create a new Connection, Database is not needed.
You can test the connection with the "Plug Button" (fourth from left)
Save it with the (Diskette :) ) (third button),
Connect with the check Button (first one) or press [Enter],
Delete existing Connection with the trash Button
Or just leave (cancel) with the last Button (if you're connected, current connection will be closed).

![2024-08-18_17h43_35](https://github.com/user-attachments/assets/4bbc2ab5-89ec-4009-a323-a46bd01df5d3)


## **Select Existing Connection**

![2024-08-10_17h32_07](https://github.com/user-attachments/assets/a6b17536-f2fa-4f17-a5aa-efe92b922061)


## **Select your Working Database**

![2024-08-10_17h28_10](https://github.com/user-attachments/assets/290b95c5-1e53-46a2-95b2-081c0535416e)


## **Object Pannel** [Ctrl] + [J]

![2024-08-10_17h13_10](https://github.com/user-attachments/assets/be691cec-22bb-43f1-a3e3-05c1b8dfa62d)


## **Edit Extended Propperties** with [Ctrl] + [p]
Expand the tree, Expand the object type you want, doubble click on the object name, fill in the comments for the object (top) and the columns,
in the "Comment" column, when your'e done with the object click on "Grabar". In the Top right side of the window you can see a combo "MS_Description",
this is the default, but you can also set your own Labels for different purposes, by example if you want to identify the tables with sensitive data
you can use a custom label "SensitiveData" or "Security", then with my [DatabaseDictionary](https://github.com/CristianSolervicens/DataBaseDictionary.Net/wiki/Wellcome-to-DataBaseDictionary-Wiki-!!!) application you can choose the same Label Name and select "Only With Comments"
checkbox and only those objects with the label will be documented (the output is a html file).

![2024-07-26_23h26_33](https://github.com/user-attachments/assets/8b440a5e-17d5-4e10-94ff-a338f335b4eb)


## **Find Tables and Views By Column Names**
Press [Ctrl] + [J] to show the Objects Pannel. Enter the name in "Buscar" field (below the Objects list),
press mouse right click over the Object list and select the action you want. 

![2024-07-26_23h27_42](https://github.com/user-attachments/assets/b8938d3d-05d4-43b4-bb24-68ed16a7445a)


## **Find Stored Procedures, Triggers, Functions by Text inside and Review/Edit their content**
Press [Ctrl] + [J] to show the Objects Pannel. Enter the text to search for in "Buscar" field (below the Objects list).
Mouse right click over the Object list and select the action you want.

![2024-07-26_23h29_30](https://github.com/user-attachments/assets/f0231327-ff87-463e-9f11-0f4906770516)


## **Easily execute your common Scripts from a lis** pressing [Ctrl] + [i]
It's simple SQL saved on the "CommonTasks" folder with .sqc extension, inside them you can put placeholders
for parameters like this #ParamName#, if the parameter is a string you must put it between cuotes '#ParamName#'

![2024-07-26_23h37_32](https://github.com/user-attachments/assets/2b0e8ec7-cd2f-4fac-aef3-7b57357e9582)


## Code **Snippets** [Ctrl] + [.]
And your snippet will be pasted in the editor with the right indentation.
Snippets support placeholders completion (denoted like this \<PlaceHolderName\>) pressing [Ctrl] + [-] you can jump to the next
placeholder.

![2024-08-10_16h30_51](https://github.com/user-attachments/assets/ee8e9f20-2ece-4b68-90da-4c0375203b6a)


## **Insert Column Names** Show the object Pannel [Ctrl] + [j]
Select your target Table Name, select the columns and press [Enter]. Your column names will be pasted into the editor
with the rigt indentation.

![2024-08-10_16h35_37](https://github.com/user-attachments/assets/bdcaf3d1-39b0-41b1-86e0-1d8002384b47)

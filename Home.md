# glassCeilingUsers Table
* userID (primary key, auto, num) 
* Email (text)
* Password (text)

# Scientists Table
* scientistID (primary key, auto, num)
* firstName (text)
* lastName (text)
* category (text)
* birthdate (date)
* card (text)
** quote
** birthdate
** deathdate
** personal biography
**achievements

INSERT INTO jlr151.scientists
(
firstName,

lastName,

category,

birthdate,

card
)

VALUES
(
'Marie',

'Curie',

'Science',

'1867-11-07',

'1.jpg'

)

# Collection Table
* userID
* scientistID

# Categories
* science
* technology
* engineering
* math


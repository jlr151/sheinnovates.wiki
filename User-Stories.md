GIVEN I do not have an account
WHEN I try to access any page
THEN I will be redirected to the login/registration page

GIVEN I am a user AND I am not logged in
WHEN I  try to access any page
THEN I will be redirected to the login/registration page

GIVEN I am a user AND I have logged in
WHEN I try to access any page
THEN I will be able to

WHEN I login in successfully
THEN I am redirected to the categories page

WHEN I click on a category
THEN I am redirected to a list of scientists in that category

GIVEN that the scientist is not already in my array (locked)
WHEN I click on the scientist
THEN I am redirected to a game/quiz

WHEN I successfully finish the game/quiz
THEN the scientist is added to my array

GIVEN I do not successfully finish the game/quiz
THEN I am redirected to replay the game/quiz

GIVEN that the scientist is in my array (unlocked)
WHEN I click on the scientist
THEN I am redirected to the scientists card

WHEN a scientist is unlocked
THEN the users level goes up

WHEN any page loads
THEN the users level appears in the header
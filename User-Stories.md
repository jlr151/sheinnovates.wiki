Given I do not have an account
When I try to access any page
Then I will be redirected to the login/registration page

Given I am a user AND I am not logged in
When I  try to access any page
Then I will be redirected to the login/registration page

Given I am a user AND I have logged in
When I try to access any page
Then I will be able to

When I login in successfully
Then I am redirected to the categories page

When I click on a category
Then I am redirected to a list of scientists in that category

Given that the scientist is not already in my array (locked)
When I click on the scientist
Then I am redirected to a game/quiz

When I successfully finish the game/quiz
Then the scientist is added to my array

Given I do not successfully finish the game/quiz
Then I am redirected to replay the game/quiz

Given that the scientist is in my array (unlocked)
When I click on the scientist
Than I am redirected to the scientists card
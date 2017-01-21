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
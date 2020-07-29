# Positive Test Cases (Happy Path)

Can happen in the content of operations when operations are correct. We expect to get positive evaluation. 

* Baby with no immunizations
* Child with no immunizations
* Adult with no immunizations
* Baby with some up-to-date immunizations and others not completed
* Child with some up-to-date immunizations and others not completed
* Adult with some up-to-date immunizations and others not completed

# Negative Test Cases - Don't conform to IG

Server should probably come back with a "fatal" error. 

* Patient without date of birth
* Patient with date of birth in the future
* Patient without gender
* Vaccination with invalid CVX code
* Vaccination without vaccination date

# Negative Test Cases - Clinical data has a problem

Operation is valid but the content has big problems. 

# Test Cases to Avoid

Don't write test cases that test specific forecasting conditions. The focus is not the forecasting logic. 
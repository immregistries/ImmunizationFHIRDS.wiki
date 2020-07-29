# Positive Test Cases (Happy Path)

Can happen in the content of operations when operations are correct. We expect to get positive evaluation. 

* Patient with no immunizations
* Patient with one immunization
* Patient with multiple immunizations (in same series)
* Patient with multiple immunizations (in different series)
* Patient with completed series of immunizations 
* Assessment date in the past

# Negative Test Cases - Don't conform to IG

Server should probably come back with a "fatal" error. 

* Assessment date in the future
* Patient without date of birth
* Patient with date of birth in the future
* Patient with date of birth in the far past (pre-1910)
* Patient without gender
* Immunization without .status populated
* Immunization with unpopulated .vaccineCode
* Immunization with invalid CVX code in .vaccineCode
* Immunization without vaccination date in .occurrenceDateTime
* Immunization with unpopulated .patient reference
* Immunization without occurrence[x]
* Immunization with occurrenceString populated
* Immunization with occurrenceDateTime in the future
* Immunization with occurrenceDateTime before the date of birth of the patient

# Negative Test Cases - Clinical data has a problem

Operation is valid but the content has big problems. 

* Immunization.status = entered-in-error (CDS engine should not consider this "valid")
* Immunization.status = not-done (CDS engine should not consider this "valid")
* Immunization with inactive CVX code for the occurrenceDateTime in .vaccineCode
* Immunization with an unsupport (for forecasting purposes) CVX code (eg Rabies, Yellow Fever)
* Immunization with occurrenceString populated
* Immunization where the dose was expired at the time of administration
* Immunization that was administered while the patient was too young
* Immunization that was administered while the patient was too old
* Immunization that was administered too soon after a previous dose
* Assessment Date in the past, but including an Immunization with an administration date after the Assessment Date


# Considered but not Included

* Sub-potent doses - the elements are not required by the profile
** recalled vaccine, storage issues, etc
* Patient.gender values of other or unknown
* Missing Patient.identifier and Patient.name
* Inappropriate vaccine administered (eg. flu vaccine to someone who shouldn't get it)
* Product conflict
* Insufficient quantity

# Test Cases to Avoid

Don't write test cases that test specific forecasting conditions. The focus is not the forecasting logic. 
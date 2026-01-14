# ciel
The Contraceptive Initiative Electronic Ledger, made for SHAG at Wheaton College MA for the purposes of assisting with the inventory and distribution of contraceptives

The design document follows:

# C.I.E.L. (Contraceptive Initiative Electronic Ledger)

Remember to develop this with github

Probably write in python, then turn into exe, then figure out how to make the exe run from a usb drive on any computer, namely those without python installed

Future SHAG exec should copy Ciel onto the shared google drive every time she is accessed, that way if her usb is ever lost she can be copied from the drive onto a new usb
Have a reminder to do this on shutdown

I think how much to put in a drop is outside the scope of this program, so each time we do a drop we should fill out a google sheets drop form so that we can look back at the last drop and then adjust things based on new demand

## Inventory Tracking
Allows you to add to count after an order
Allows you to decrease count after a drop
Allows you to submit a recount (compares to old count and determines if the recount resulted in an increase or a decrease)
Needs to be dynamic
There should be general types of inventory such as
    - Standard external condoms
    - XL external condoms
    - Non-latex condoms
    - Internal condoms
    - Dental dams
    - Lubricant sachets
    - Pregnancy tests
    - Plan B
You should be able to add and remove general types, just in case
Each type is like it's own ledger (these types will be classes)
These mini-ledgers will be made up of the lowest data type (class)
Its attributes will be the brand, quantity, and expiration date (month/year)
The expiration date is by far the most important and will determine how the items are sorted within the ledger


When the program is started up, it will ask for the current date (or check system clock for it)
It will then prompt the user for permission to purge expired contraceptives (by using pop()) and it will then provide them a list of the items purged

I could (and should) have this run on xls or csv files as opposed to txt, that way the user can get a printout of the ledger and update files directly. Each type should have a file, whereas the totals of each types should be calculated on startup and presented as a list of the types.
Each type should have a function that totals how much it has and reports back

## Intelligent Suggestions
It should keep track of usage over time (purged expiration won't count towards usage)
Essentially it will do basic stats to understand the rate of use (per semester)
It should update its recommendations every semester
So if we use 2 pregnancy tests per month, that's something like 6 or 7 a semester
If we do a big drop of 1500 standard condoms and then 2 drops of 500, that's 2500 in that semester
These things are so variable so it has to be by the semester
It should add together the last two semesters of use
If the amount in storage falls below that number, it should tell us to buy more
Using the pregnancy test example, if last semester we used 7 and the prior semester we used 6, between the two we used 13 so if the amount in storage falls below 13 it tells us to buy more
Using the standard condoms example, if last semester we used 2500 and the prior semester we used 2000, the total is 4500 and it will warn us to buy more when the supply drops below 4500
How much we should buy is a bit more on us because expiration dates are so variable
Like if we find pregnancy tests that expire in 2 years, we probably want to look at that last year total (13) and then multiply it by 2 to get 26, then use our discretion to order (probably buying a pack of 40).
Ultimately how much to buy is up to the user, when to buy is suggested by Ciel
1. Download all flights for the month 2019 Jan 

https://www.transtats.bts.gov/Tables.asp?DB_ID=110&DB_Name=Air%20Carrier%20Statistics%20%28Form%2041%20Traffic%29-%20%20U.S.%20Carriers&DB_Short_Name=Air%20Carriers# (Jugunu & Ashish)

2. Design & Implement Rotation Builder to perform following tasks: (Ashish)

* Accept bid month, carrier and create Pilot/FA Rotations
* Interact with Rotation Rule Engine to get the rules to build the FA/Pilot Rotations

3. Design & Implement Rotation Rule Engine to perform following tasks: (Jugunu)

* 	Read the rules from text file and create a simple rule engine
* 	For a given rotation identify if it is valid or not based on the rules. If it is not valid send error explaining the rule failure to the calling component.

4. Review following rules and see if we can add any more rules. We'll keep it simple and add more later. We can use some of these rules in building the Rotation Rule Engine component described in step 3.(Jugunu/Ashish/Mani)
* https://github.com/mani001/flight-crew/wiki/Pilot--FAA-rules
* https://github.com/mani001/flight-crew/wiki/FA-FAA-Rules

4. Create new AWS account and create three users to give access to them for EC2, S3, and Lamda (Mani)
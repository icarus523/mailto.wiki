# MailtoManage.py

A helper script for the main "mailto.py" script. This script's main purpose is to manage the email data JSON file utilising a GUI.  
As of v0.6, this script now also includes authentication to user/password plus signing of the email_data.json file, therefore preventing unauthorised changes to the data file.   

## Examples: 

Format for Email Group JSON objects:   

     {
        "Email Details": [{
                "Email Hash": "4edd12c75a2f0887b28ea30a884c644f9f1e8809ed3b496a4aaf663e454ddb9e",
                "Group": "EGM IGT"
             }, {
                "Email Hash": "c2c28fe5615f9a842cfa3dc7d0274d231177558a33b78625f31de954486c510c",
                "Group": "Reef Casino"
         }]
     }

## Password Generation:
A new feature of the script utilises a password hash to verify the user. To include a new "authorised" password in the script just use the following function in python: 

        password_hashed = hashlib.sha256("My Secret Password".encode()).hexdigest()

Change the following in the source code to include new Hashed Password: 

        # Blank password: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
        valid_passwords = ["e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"]



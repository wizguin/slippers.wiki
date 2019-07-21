This part of the wiki assumes some knowledge on web servers.

## Installing Python Dependencies
Run the following command in the Slippers directory:  
pip install -r requirements.txt

This should install all the necessary Python dependencies.

## Setting up the Media Server
1. Drop the media server you downloaded onto your web server, if you're using XAMPP this is the htdocs folder.
2. Move login.php from slippers/www/php/ into the php directory on the media server.
3. You'll need to change the following line of login.php, so that it matches your database configuration:  
`$db  = new mysqli("127.0.0.1", "root", "password", "slippers");`
4. You don't really need to modify anything else right now, setup.xml includes most of the game configuration and should already be set up. If you aren't running the server locally you will need to change the world configuration:  

```
<Worlds>
  <Blizzard>
     <IP>localhost</IP>
     <Port>6114</Port>
     <Zone>w1</Zone>
  </Blizzard>
</Worlds>
```
You can also add more worlds here if you choose to. If you're using the 2007 client, then the worlds are a little more complex to change, and must be set in the chat___.swf file.

## Importing MySQL database
Next you will need to set up the database, this is done by importing the slippers.sql file found in slippers/www/

If you're using phpMyAdmin:
1. Create a new database named "slippers".
2. Navigate to the new database, then navigate to "Import".
3. Browse for the slippers.sql file, and import.

Passwords are hashed using bcrypt. There is one sample user in the database already:  
User: user  
Password: test

***
[Continue to next section](https://github.com/wizguin/slippers/wiki/Configuration)
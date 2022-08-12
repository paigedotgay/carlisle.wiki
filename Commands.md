Carlisle uses both Slash Commands (which you type in the same area you normally type messages), and Context Commands, which show if you right click a user or message and select Apps. The list of Slash Commands below note if they can be used from context menus.

## How to Use Commands
To use a command, either type a slash (`/`) in the Discord message input, or click/tap the `+` button on the left side and select Use Slash Command.  
![image](https://user-images.githubusercontent.com/19333607/184281655-dc9420fa-afd1-42d1-a4cf-d022fe131ed3.png)

Some commands can be used if you right-click/hold a message or a user image.  
![image](https://user-images.githubusercontent.com/19333607/184281726-1dcda70a-bfa9-447c-baff-f871b0ff3e6b.png)


# Ask
/Ask queries WolframAlpha for information. It can answer general questions, such as definitions of words, conversion of measurements, etc.
- This command is Ephemeral by default.  
![image](https://user-images.githubusercontent.com/19333607/184275960-0bad2994-48d8-449a-be2c-27c078b8d693.png)

# Info
/Info gives information about Carlisle, a user, or a guild, depending on what you select.
- Info about User can be used from the User context menu.
- This command is Ephemeral by default.  
![image](https://user-images.githubusercontent.com/19333607/184276056-5a62ab76-8460-4e0a-bf74-2d9ac81282a7.png)  
(the image above is not an up to date representation of current stats)

# Move
/Move takes a message from a channel and recreates it in another. You may select to delete the original message by using *cut* mode (if you have the correct permission.
- Carlisle will do their best to move any attached files or embeds.
- When **copy** mode is used, their will be a prompt that allows you to view the original message, this does not work for users who cannot see the channel the original message was posted in.
- This command can be used from the Message context menu.
- This command gives an Ephemeral response, but the recreated message is Non-Ephemeral.  
![image](https://user-images.githubusercontent.com/19333607/184276636-a596939f-3eff-4b53-a677-2b4fdd8ba218.png)

# Role-Signup
/role-signup has 3 modes, but all are used for creating a set of buttons that users can use to give themselves roles. Similar to Reaction-Role type bots.
- `select-roles-mode` has you select the roles that you want to have buttons for. This mode is always the recommended one.
- `exclusion-mode` creates a button for every role that you can give another, then you *exclude* the roles you *don't* want buttons for. If you aren't careful you may create buttons you don't want.
- `all-roles-mode` creates a button for *every role* that you can give another user. This is almost never recommended.
- This command is always Non-Ephemeral.  
![image](https://user-images.githubusercontent.com/19333607/184278033-4564661f-dbf0-402d-b1d1-4a6ff37864db.png)

# Roll
/roll is a dice-roller
- This command is Non-Ephemeral by default.  
![image](https://user-images.githubusercontent.com/19333607/184278239-b17d3e3b-6815-4619-9e03-9029c69bdccf.png)

# Warframe
/warframe fetches information from the Warframe API, currently only getting information about the Void Trader is supported
- This dynamically selects whether it will be ephemeral or not depending on response, but will allow you to override it.  
![image](https://user-images.githubusercontent.com/19333607/184278520-6594d64c-0af2-4ed4-bc16-c238ffcdfe17.png)


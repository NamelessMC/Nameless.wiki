## Using the API
In order to use the API, the API key must be verified. This is done by passing the API key within the URL, as follows:

`example_site.com/api/v2/API_KEY/action`

where `API_KEY` is the API key used, and `action` is the specified action.

All UUIDs returned by the API are without dashes. The API accepts UUIDs both with and without dashes as parameters.

The API will also return whether there was an error or not, with the `error` field (either true or false). If true, there will also be a `message` field containing the error message.

Here is an example of the API being used on `setGroup`. Please note that the parameters are in the body.
![Example webhook](https://lucent.host/iCOZC1.png)

## Actions
### `info` GET
No parameters required. Returns in json format:
* `version` - string: NamelessMC version, e.g. `2.0.0-pr3`
* `version_update` - array:
    * update - whether there is an update available, true or false
    * version - the version for the available update ("none" if no update available)
    * urgent - whether the update is urgent (ie a security fix), true or false (false if no update available)
* `modules` - array: list of enabled modules

Any suggestions?

### `getAnnouncements` GET
Returns all announcements in json. No parameters required. You can optionally add a UUID GET parameter so that only announcements the player should see will be returned
```json
{
  "announcements" : [
    {
      "content" : "This is an example announcement",
      "display" : ["Home", "Forums"],
      "permissions" : ["Guests", "Standard", "Moderator"]
    },
    {
      "content" : "This message will be displayed on join by the plugin",
      "display" : ["Plugin", "Vote"],
      "permissions" : ["Guests", "Standard", "Moderator"]
    }
  ],
  "error": false
}
```
### `register` POST
The `register` action will register a specified user. The required POST parameters are as follows:
* `username` - the Minecraft username of the user
* `uuid` - the Minecraft UUID of the user (with or without dashes) (must be unique) 
* `email` - the email address of the user (must be unique)

If there is an issue with the POST request, the API will display an error containing information about the issue.
Otherwise, an email will be sent to the user, asking them to visit the website to complete registration.

The register method response, if email verification is **disabled**, is as follows:
```
{
  "message": "Please click on the following link to complete registration:",
  "link": "http://example.com/complete_signup/?c=CODE",
  "error": false
}
```

The register method response, if email verification is **enabled**, is as follows:
```
{
  "message": "Please check your emails to complete registration.",
  "error": false
}
```

### `userInfo` GET
The `userInfo` action will retrieve information about a specified user. One parameter: `uuid`.

The output is a JSON object containing:
- `exists` - Whether an account with the provided username or uuid exists. If this is false, all other fields will be missing.
- `username` - the Minecraft username of the user
- `displayname` - the custom displayname of the user on the website
- `uuid` - the Minecraft UUID of the user (without dashes)
- `group_id` - the numeric ID of the user's primary group
- `group_name` - the name of the user's primary group
- `registered` - UNIX timestamp of when the user registered
- `banned` - whether the user is banned from the website or not (either 1 or 0)
- `validated` - whether the user has validated their account on the website or not (either 1 or 0)

### `setGroup` POST
The `setGroup` action will set a specified user's group on the website. The required POST parameters are as follows:
- `uuid` - the Minecraft UUID of the user
- `group_id` - the website group ID of the group to change the user to

### `createReport` POST
The `createReport` action will create a report about a given player. The required POST parameters are as follows:
- `reporter_uuid` - the Minecraft UUID of the user creating the report
- `reported_username` - the Minecraft username of the user being reported
- `reported_uuid` - the Minecraft UUID of the user being reported
- `content` - the reason for the report's creation (max 255 characters)

The method will return an error if the user creating the report has not yet registered on the website.

### `getNotifications` GET
The `getNotifications` action will return a list of alerts a user has. The required GET parameters are as follows:
- `uuid` - The Minecraft UUID of the user

The method will return error 16 if the user does not exist on the website, otherwise it will return a json list with alerts.

Available types:
- `message` - A new private message for the user
- `like` - Someone has liked a post by the user (coming soon)
- `profile_post` - Someone has left a comment on the user's profile
- `profile_post_reply` - Someone has replied to a comment on a profile
- `thread-reply` - Someone has posted in a thread the user is watching (coming soon)
- `follow` - Someone has followed the user (coming soon)
- Please note that modules may add their own notification types, so your application should be able to handle unknown notification types.
```
{
    "notifications": [
        "0": {
            "message" : "Samerton has liked your post",
            "url" : "https://example.com/forum/view_topic/?tid=5?post_id=813
            "type" : "like",
        },
        "1": {
            "message" : "Partydragen has left a comment on your profile"
            "url" : "https://example.com/profile/Derkades/354"
            "type" : "profile-comment"
        }
        "2": {
            "message" : "Very important"
            "url" : "https://example.com/something"
            "type" : "message"
        }
    ],
    "error": false
}
```

### `serverInfo` POST
The `serverInfo` action is used by the plugin to send server information to the website. The required POST parameters are as follows:
- `info` - Json string with server information.

This JSON string will look something like this:
```
"max-memory" : 954728448,
"free-memory" : 344910960,
"allocated-memory" : 515899392,
"tps" : 20,
"server-id" : 3,
"players" : {
  "09948878fe2044e3a07242c39869dd1f" : {
    "ip" : "127.0.0.1",
    "name" : "Derkades",
    "rank" : "Admin",
    "balance" : 200,
    "location" : {
      "world" : "world",
      "x" : -80,
      "y" : 64,
      "z" : -116
     }
     "placeholders" : {
       "player_level" : "13"
     }
   }
  "2f778755502c4fb7ae96493d6429e8f3" : {
    "ip" : "127.0.0.1",
    "name" : "Samerton",
    "rank" : "Developer",
    "balance" : 56,47,
    "location" : {
      "world" : "world",
      "x" : -541,
      "y" : 82,
      "z" : 851
     }
     "placeholders" : {
       "player_level" : "13"
     }
   }
}
```
If the server does not have an economy or permissions plugin installed, balance or rank may be null. Placeholders are from PlaceholderAPI. The placeholders that the plugin sends are configurable. Keep in mind that the requests by the plugin, while they are sent every 10 seconds by default, may be sent more or less frequently.

### `updateUsername` POST
The `updateUsername` action will update the website username of a user with a given UUID. The required POST parameters are as follows:
- `uuid` - UUID of user, with or without dashes
- `username` - new username for user

### `validateUser` POST
The `validateUser` action will validate a user's website account. The required POST parameters are as follows:
- `uuid` - UUID of user, with or without dashes
- `code` - code to validate user with

### `listUsers` GET
The `listUsers` action provides a list of registered users. No parameters required. Example response:
```json
{
    "users": [
        {
            "username": "Samerton",
            "uuid": "2f778755502c4fb7ae96493d6429e8f3",
            "banned": 0,
            "active": 1
        },
        {
            "username": "Notch",
            "uuid": "069a79f444e94726a5befca90e38aaf5",
            "banned": 0,
            "active": 1
        },
    ],
    "error": false
}
```

The method will return an error if the user could not be validated.

### `ingameRanks` POST
POST body is a json array of ingame ranks. Used by the plugin to send a list of ingame ranks to the website so the website can display a list of ranks in the rank sync configuration page.

Rank names may contain special characters like color codes.

```
[
    "Builder",
    "Moderator"
]
```

### `setDiscordId` POST
The `setDiscordId` action will update a player's Discord ID. The required POST parameters are as follows:
- `username` - the website username of the player who will be updated
- `discord_id` - the Discord User ID of the player to be updated


### `setGroupFromDiscord` POST
The `setGroupFromDiscord` action will update a player's website group to the applicable group from the given Discord Role ID. The required POST parameters are as follows:
- `discord_user_id` - the Discord User ID of the player to be updated
- `discord_role_id` - the Discord Role ID of the group which the player's primary group should be updated to 

### `removeGroupFromDiscord` POST
The `removeGroupFromDiscord` action will update a player's website group to the default post-validation group after removing the applicable role from the given Discord Role ID. The required POST parameters are as follows:
- `discord_user_id` - the Discord User ID of the player to be updated
- `discord_role_id` - the Discord Role ID of the group which should be removed from the player

## Error Codes
Whenever an error is returned, a code and a message will be returned. The message can be in a variety of languages, depending on the active translation on the website, so the code corresponds to a certain type of error. The error codes and their meaning are listed below.

0 - Unknown error

1 - Invalid API key

2 - Invalid language file

3 - Invalid API method

4 - No unique site ID available

5 - Unable to check for updates

6 - Invalid POST contents

7 - Invalid email address

8 - Invalid username

9 - Invalid UUID

10 - Email already exists

11 - Username already exists

12 - UUID already exists

13 - Unable to create account

14 - Unable to send registration email, please contact an admin to activate your account

15 - cURL error

16 - Unable to find user

17 - Unable to find group

18 - Unable to update user's group

19 - Report content is greater than 255 characters

20 - User creating report does not have a website account

21 - User creating report has been banned from website

22 - User already has an open report regarding the reported player

23 - Unable to create report

24 - Unable to update username

25 - Unable to update server info

26 - Invalid GET contents

27 - Invalid server ID

28 - Invalid validation code

## Future Additions
### `createTopic` POST
The `createTopic` action is used to create a new topic on the website, in a specified forum.
### Posting announcements
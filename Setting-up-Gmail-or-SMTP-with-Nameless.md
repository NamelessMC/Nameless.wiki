Gmail or SMTP can be set up with Nameless if the default email configuration doesn't work.

In order to do this, head into the AdminCP -> Core -> Email tab, and disable the "Use PHP mail() function" option.
The fields below this option need filling out depending on whether you wish to use Gmail or SMTP.

## Gmail
- The username is your Gmail address
- The password is your Gmail account password
- The name field is your site name
- The host is smtp.gmail.com

The 'port' and 'secure' fields should remain as they are.

## SMTP
- The username is the email address from your SMTP server
- The password is the password associated with your SMTP email address
- The name field is your site name, or whatever name you want to be displayed in the "From" field in the email
- The host is the hostname of your SMTP server, such as your SMTP server's IP address

You can change the 'port' and 'secure' values to whatever your SMTP server uses, however if you're unsure the default values may work.
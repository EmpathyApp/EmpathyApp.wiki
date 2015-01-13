
#### softaculous
use a descriptive name for the db
in directory: remove "wp" from the path so this field is empty (important!)
all email fields: use your own email

save login name and password
save all info that came in the email


## Wordpress setup

Assuming that we start at
http://{domain_name}/wp-admin/

Don't forget to save changes to settings!


#### plugins

install "posts 2 posts" by searching for the plugin under "add plugins"
(no config needed)


install neat skype status pro/v2 *from file* (ask SunyataZero if you don't have this)

settings -> neat skype status pro
* Visible name: set to "empathizer!" ("Call " will be prepended to the name)
* activate "initial check"


Changing the names of the web pages
settings -> permalink settings ->
Post name

settings -> discussion
Uncheck "Allow people to post comments on new articles"


Pages -> Add new

Title: "Home"
edit permalink: [nothing]
Shorcode: [skype skypenames="echo123, tord_dellsen, infinitytaal, empathizer_tord"]

Title: "Email form"
Shortcode: [ea_email_form]

Title: "Email sent"
Shortcode: [ea_email_sent]

Title: "Donation form"
Shortcode: [ea_donation_form]

Title: "Donation sent"
Shortcode: [ea_donation_sent]


####
Appearance -> Customize -> Static front page -> A static page -> Front page -> Home

Appearance -> Customize -> Widgets
Remove everything except for "meta"
Add "Pages", sort by page id
"save & publish"






admin login


ftp connection



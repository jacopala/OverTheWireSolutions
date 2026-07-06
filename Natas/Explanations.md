
#### Natas0
Use Ctrl+Shift+I to use the [[Web Developer Tools]], which lets you view the HTML which contains the hidden password

#### Natas1
Same as Natas0, however right clicking the page to open the [[Web Developer Tools]] is not an option this time

#### Natas2
Looking at the HTML, we can see that there is an image file called "files/pixel.png"
Using this, we can assume that there is a directory named "files/" included in the DOM
Going to http://natas2.natas.labs.overthewire.org/files/ shows the contents of the directory and shows a file named "users.txt" containing the password for natas3

#### Natas3
Hidden in the HTML is a message saying that it cannot be found by Google
Looking up what would disallow Google from finding a site will lead a guide:
https://developers.google.com/search/docs/crawling-indexing/robots/create-robots-txt
In short, Google's web crawler will read through a "robots.txt" file to see which agents can view which files
adding "/robots.txt" to the end of the current URL will show:
User-agent: *
Disallow: /s3cr3t/
Viewing the "s3cre3t" directory will show the "users.txt" file containing the password

#### Natas4
The website prompts the user to come from the URL "http://natas5.natas.labs.overthewire.org/"
When requesting connections to websites, you can send additional information known as [[Request Headers]]. Under the "Network" tab in [[Web Developer Tools]], selecting the current website "index.php" will show the available Response and Response Headers.
For the solution, you will need to manually specify the "Authorization" and "Referer" Headers with the [[curl]] command.
The command:
curl http://natas4.natas.labs.overthewire.org -H "Authorization: Basic (insert jumble of characters)" -H "Referer: http://natas5.natas.labs.overthewire.org"

#### Natas5
Similar concept to Natas4, use the [[curl]] command to adjust the request headers. Use the browser to log in and grab the Authorization key and adjust "Cookie: loggedin=0"
The command:
curl "http://natas5.natas.labs.overthewire.org" -H "Authorization: Basic (key)" -H "Cookie: loggedin=1"

#### Natas6
Following the link to the sourcecode will show where the file containing the requested secret password is stored.
http://natas6.natas.labs.overthewire.org/includes/secret.inc

#### Natas7
Observe how the link changes when the blue refs are followed. 
ending in: index.php?page=home
Given: "hint: password for webuser natas8 is in /etc/natas_webpass/natas8"
The link can be changed to:
index.php?page=/etc/natas_webpass/natas8
To manually search through the contents available to the website

#### Natas8
Viewing the source code shows:
$encodedSecret = "3d3d516343746d4d6d6c315669563362";
function encodeSecret($secret) {
    return bin2hex(strrev(base64_encode($secret)));
}

Run this line in an interactive PHP shell
php > echo base64_decode(strrev(hex2bin($encodedSecret)));
oubWYf2kBq
This is the secret to submit

#### Natas9
Viewing the source code and using the site:
passthru("grep -i $key dictionary.txt");
serves as the vulnerability using $key as the input
changing key to something like: "asdf"; (command);" allows us to gather more information by essentially forcing the site to run the separate commands:

grep -i asdf; (returns nothing)
(command); (allows user input of commands)
dictionary.txt (does nothing)

We can use a similar strategy to Natas7 to input
"asdf"; cat /etc/natas_webpass/natas10;
and return the password of the next level

#### Natas10

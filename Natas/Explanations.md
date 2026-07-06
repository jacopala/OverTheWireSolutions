
#### Natas0
Use Ctrl+Shift+I to use the [[Web Developer Tools]], which lets you view the HTML which contains the hidden password

#### Natas1
Same as Natas0, however right clicking the page to open the [[Web Developer Tools]] is not an option this time

#### Natas2
Looking at the HTML, we can see that there is an image file called "files/pixel.png"
Using this, we can assume that there is a directory named "files/" included in the DOM
Going to http://natas2.natas.labs.overthewire.org/files/ shows the contents of the directory and shows a file named "users.txt" containing the password for natas3

#### Natas3

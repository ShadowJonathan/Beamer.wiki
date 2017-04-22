So first off, you need to install golang, a ~~beautiful~~ programming language that you can install and program in.

You have to install it, through [here](https://golang.org/dl/), and select your OS.

After you've installed it, it gets a bit difficult.

If you're on windows, you're fine, but it's more difficult for OS's like linux and OSX, so i wont do them here.

After installation, go to control panel (not settings, **control panel**, windows 10 fucked up that definition), then from there go to system > advanced settings > environmental tables.

(or just type in "edit environmental" in search and it'll probably pop up)

Then you'll probably see something like this:

![](http://csharpcorner.mindcrackerinc.netdna-cdn.com/UploadFile/6cde20/use-of-environment-variable-in-windows-8/Images/environment-variable-in-windows8.png)

Click "NEW", and add a variable named "GOPATH", with a explorer address (something like `C:/mygo`) to a folder in your hard drive.

After that, you're technically set for go programming, and for go-source-file execution, which is what you want.

After that, open cmd, and do `go get golang.org/x/crypto/nacl/secretbox && go get github.com/bwmarrin/discordgo`

If it doesnt come back with any errors, continue.

If it *does* come back with something like "git not installed", install git with something like [this](https://www.atlassian.com/git/tutorials/install-git).

Navigate to the folder you wanna install beamer in with basic MS-DOS commands (`cd`, `dir` and `mkdir`, read up on it if you dont know).

Do `git clone https://github.com/ShadowJonathan/Beamer`, and it'll clone into a folder called `/Beamer`

Go into the folder with explorer, and double-click `update.bat`, that will install onedialog for you too.

Get your token and save that to a file named `Token`, or `Token.txt` if you wanna use notepad.

(i made a wiki on how to get your token [here](https://github.com/ShadowJonathan/OneDialog/wiki/Get-yer-token!))

After that, you should be settled and can just double-click the program called "Beamer.exe", and get your bot up and running ^^
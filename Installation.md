## Getting Started

First of all, if you liked the project, go to the project URL here and please consider giving us a star. It motivates us to do more! 

Before we start, there are few necessities to be fulfilled:

* Any Linux distribution
* Python 3 
* Git

Once you make sure these are available and working on your Linux box, go to your favorite location on your machine (home, desktop etc) and open a new terminal session.

## Cloning The Tool

`git clone https://github.com/abhi-r3v0/Adhrit.git`

## Installing Dependencies

Once that completes, you'll have the **'Adhrit-master'** folder. Change your working directory to Adhrit-master (or whatever you've renamed it to):

`cd Adhrit-master`

Adhrit installs all it's dependencies automatically with a script.

`python3 installer.py`

## Obtaining VirusTotal API key

This is important if you are going to use ADHRIT for malware analysis purpose.
**VirusTotal** is a platform that helps in identifying if a given malicious file or URL is already listed on anti-virus databases curated from various well-known anti-virus engines.
Here is a very good tutorial to help you get yourself your VirusTotal API key.

## Configuring

Once you have the API key, get back to the ADHRIT directory. Open the `config` with your favorite text editor. You will see 

`[config-data]`

`vt_api_key = `

Input the API key you obtained against the vt_api_key field without any quotes. It should look like this:

`[config-data]`
``
`vt_api_key = 0123456789#random#abcdefgh `

Save the changes and exit the editor. 

## Testing
Make sure the working directory is the tool directory (i.e, Adhrit-master) and do:

`python3 adhrit.py -h`

If everything has been set up fine, you'll see something like this

![](https://blobscdn.gitbook.com/v0/b/gitbook-28427.appspot.com/o/assets%2F-LUnxXclu30RJzWk0Ya6%2F-LUoraHOmtFcGXsxi0nn%2F-LUp-0rMAWTZl7q2Tg79%2Fss1.png?alt=media&token=d54d0d0d-1927-4a76-bf35-c4ab7ad4e067)

Congratulations! You are all set! 
Head over to the **Features and Usage** section to know the different features and uses of the tool.
# Hello!

You've been redirected to this page because you're most probably a (potential) player of Frontline that expressed their concerns over using an executable downloaded from the internet just to play an Arma mod.

First of all, **that's fine!** It's good to be suspicious because you should care about your security and the security of your computer.
We too care about the security and that's why we underwent many steps to make the launcher more secure (see below), but let's start with the basics.

# TL;DR
Yes, we know that you can set the game up perfectly fine by yourself. We built the launcher not for you but for  **everyone else** to ensure that THEY also can have the right mods and are connected to the right TS server so that YOU can play and communicate with them.

Using the launcher is safe because it's signed with a Code Signing Certificate using my real name and it's not in my professional interest to be known as someone spreading viruses. Not convinced? Search if people have caught any viruses using this launcher on google.

# Why are we using the launcher for Frontline

```to be filled later```

# Why using the launcher is safe

## It's open source
First of all, [the launcher is Open Source](https://github.com/overfl0/Bulletproof-Arma-Launcher). What this means is that literally anyone can download and analyze the whole source code of the launcher to see if it's not doing anything fishy. To do that yourself just open [this link to Github](https://github.com/overfl0/Bulletproof-Arma-Launcher).

## Build environment available
That's all nice and all but what about all the libraries and other dependencies for the launcher?

Well, we've got you covered! There are [scripts that create a build environment inside a Virtual Machine for you](https://github.com/overfl0/Bulletproof-Build-Environment). You can use that Virtual Machine to build the exact same launcher that we're using but this time it will be built by you! :)

What's even more interesting: if you want, you can even customize the launcher and adapt it to be used by your own community. [There is even a whole wiki page about this.](https://github.com/overfl0/Bulletproof-Arma-Launcher/wiki/Launcher-management)

## How can I know that you're using this source code for the exe
Just as with literally every other program on the internet [(with a few exceptions for ultra-secure software)](https://en.wikipedia.org/wiki/Deterministic_compilation), you can't :)

That's why each Frontline launcher release is digitally signed with a Code Signing Certificate so that you know that this is the version that we've released and no one (not even a virus on someone's computer) has modified it since it has been signed.

How to check that? The first time you will run the launcher, Windows will ask you if you agree to run a program downloaded from the internet *"Signed by &lt;Name Surname&gt;, Open Source Developer"*. That's the popup box that you probably always click on without even thinking about it.

Also note that to get such a certificate, you need to pay real money (and it's not cheap!), send your ID, get approved by a Certificate Authority, etc...

That's why most open source projects never sign their programs, which makes our executable more trustworthy than most open source projects ;).

## Other

Did I mention that we're using https? :) (as everyone should, these days...)

## I'm still not convinced
In that case, let the community be the judge.

This launcher has been used by both Frontline and Tactical Battlefield communities since 2015. If it was doing anything fishy, then someone must have noticed that. You're free to google about the launcher to see if anyone has ever had any problem with the executable doing malicious things.
## If you've never used UT computing resources before
You'll need to first [create a Linux account through OIT](https://setuplinux.utk.edu/).

You must activate the PulseSecure VPN to connect remotely to the computing resources.
[Inctructions for activating the VPN](https://utk.teamdynamix.com/TDClient/2277/OIT-Portal/KB/ArticleDet?ID=130338&_gl=1*7fviih*_ga*MTk5NzMwNDQxLjE2ODI0MzU2ODc.*_ga_275S8CRNYW*MTY4OTE2ODI4Mi40LjEuMTY4OTE2OTM5OC4wLjAuMA..)

## Get a shell on your laptop
* If you have an Apple
  * You have a [built in terminal called Terminal](https://support.apple.com/guide/terminal/welcome/mac)
* If you have Windows 10
  * You have a [built in terminal called Powershell](https://docs.microsoft.com/en-us/powershell/scripting/windows-powershell/starting-windows-powershell?view=powershell-7)
* Some other version of windows or Powershell not working? 
  * [[Using PowerShell for the first time]]
  * Try [mobaxterm](https://mobaxterm.mobatek.net/)

## SSH
Time to try it out! At the command line prompt:
```
ssh yourusername@centaur.ag.utk.edu
```
Wow, you are connected to a supercomputer miles away! (Well, like 1/2 mile away)

## Access Spack system.

Within your home directory, update your `.bash_profile` to add the following:

```
export SPACK_ROOT=/pickett_shared/spack
PATH=$PATH:$HOME/bin:$SPACK_ROOT/bin
. $SPACK_ROOT/share/spack/setup-env.sh
```

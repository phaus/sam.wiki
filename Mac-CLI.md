## MacOS CMD
* http://ss64.com/osx/
* http://www.macwrench.de/?title=Macwrench:Manpage

## List all Applications
    find /Applications/ -name "Info.plist" -exec echo {} \; -exec cat {} \;

## List System infos
Software Version
    sw_vers

    system_profiler

## (Apple) Software Update
    sudo softwareupdate -i -a

## Tools
* http://sourceforge.net/p/plist/blog/
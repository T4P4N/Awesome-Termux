# Awesome Termux [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)


# Introduction
 - Termux is an Android terminal emulator and Linux environment app that works directly with no rooting or setup required. A minimal base system is installed automatically - additional packages are available using the APT package manager.

* [Termux wiki](https://wiki.termux.com/wiki/Main_Page) 
* [Github](https://github.com/termux/)
* [Gitter](https://gitter.im/termux/termux)
* [Facebook Page](https://facebook.com/termux/)
* [Facebook Group](https://facebook.com/groups/termux/)
* [Twitter](https://twitter.com/termux)
* IRC Channel #Termux on freenode

### [How termux is different from Linux](https://wiki.termux.com/wiki/Differences_from_Linux)

### Termux:Addons
Termux has some extra features. You can add them by installing addons:

[Termux:API](https://f-droid.org/en/packages/com.termux.api)
    Access Android and Chrome hardware and ABI/API features.

[Termux:Boot](https://f-droid.org/en/packages/com.termux.boot)
    Run scripts when your device boots.

[Termux:Float](https://f-droid.org/en/packages/com.termux.window)
    Run Termux in a floating window.

[Termux:Styling](https://f-droid.org/en/packages/com.termux.styling)
    Have color schemes and powerline-ready fonts customize the appearance of the Termux terminal.

[Termux:Task](https://f-droid.org/en/packages/com.termux.tasker)
    An easy way to call Termux executables from Tasker and compatible apps.

[Termux:Widget](https://f-droid.org/en/packages/com.termux.widget)
    Start small scriptlets from the home screen.

### Shells in Termux Official Repository
- Zsh
- Bash
- Fish
- Nushell
- Beanshell
- Xonsh
- IPython
- TCSH
- [Read Wiki to learn more](https://wiki.termux.com/wiki/Shells)

### Customizing Termux
- Enable Dark UI Mode in Termux
Add this line to your ~/.termux/termux.properties
```
use-black-ui=true
```
- Disable Vibration/haptic feedback
Add this line to your ~/.termux/termux.properties
```
bell-character=ignore
```
- [Oh-my-termux](https://github.com/4679/oh-my-termux)
### Text Editors and IDEs in Termux Official Repository
- emacs : Extensible, customizable text editor-and more 
- joe : Wordstar like text editor 
- jupp : user friendly full screen text editor 
- micro : Micro is a terminal-based text editor that aims to be easy to use and intuitive (notepad like keybindings crtl+c crtl+v etc.)
- nano : nano is a small and friendly editor.
- ne : Easy-to-use and powerful text editor 
- sed : GNU stream text editor (More useful in bash scripting)
- vim : Vi IMproved - enhanced vi editor 
- neovim : Neovim is an extension of Vim: feature-parity and backwards compatibility are high priorities.
- zile : Lightweight clone of the Emacs text editor
- codiad : 
* Read wiki of [Text Editors](https://wiki.termux.com/wiki/Text_Editors) or [IDEs](https://wiki.termux.com/wiki/IDEs) to learn more

### Package Management
Termux uses apt and dpkg for package management, similar to Ubuntu or Debian. Many quirks from Ubuntu are carried over here.

Install package(s):
```
pkg i <package name>
```
Update and upgrade packages:
```
pkg up <package name>
```
Remove/Uninstall Package(s):
```
pkg un <package name>
```
List files 'owned' by package:
```
pkg f <package name>
```
Reinstall a Package(s):
```
pkg re <package name>
```
Show some info about package(s):
```
pkg sh <package name>
```
Search package(s):
```
pkg se <package name> or <regex>
```
List all packages:
```
pkg list-a
```
List all installed packages:
```
pkg list-i
```
* A quick warning for root users: if you prefer to use apt over pkg - never run it as root as you will mess up file permissions and SELinux contexts so you won't be able to use it as normal user. If you did this and your environment was broken, do not ask for help - this is your own fault ! 

* [Read wiki to learn more](https://wiki.termux.com/wiki/Package_Management)

### Servers & Daemons
Termux is capable of accessing remote devices by using some common tools. It is also possible to turn a device running Termux into remote controlled server. 

- FTP Server (requires busybox):
```
busybox tcpsvd -vE 0.0.0.0 2121 busybox ftpd -w path/to/serve
```
Warning: -w allows upload 
and don't use port below 1024 or else you may get permission denied error.

- SSH server:
[Check this if you are using sshd](https://github.com/tomhiggins/TermuxSSHDsetup)

- HTTP Server:
```
busybox httpd -p 0.0.0.0:8080
```

- HTTP Proxy Server
```
tinyproxy -d
```
[Tinyproxy](https://tinyproxy.github.io/)

- MySQL/MariaDB Server
[Read
wiki page here](https://wiki.termux.com/wiki/MariaDB)
or
[Read the blog post here](https://www.nosware.com/web/install-mysql-server-termux-android/290/)

- Music Player Daemon aka mpd
[Read the wiki page here](https://wiki.archlinux.org/index.php/Music_Player_Daemon)
Or 
[Watch the Video Here](https://youtu.be/mfs3TKj9DVA)

- Bypass NAT
[Read the wiki page here](https://wiki.termux.com/wiki/Bypassing_NAT)

* [Read wiki to learn more it includes setting up ftpd, sshd, port forwarding, tor](https://wiki.termux.com/wiki/Remote_Access)

### Termux Services
To install termux services, run
```
pkg i termux-services
```
To then enable and run a service, run
```
sv-enable <service> 
```
If you only want to run it once, run
```
sv up <service> 
```
To later stop a service, run:
```
sv down <service> 
```
Or to disable it
```
sv-disable <service>
```
* [Read wiki to learn more](https://wiki.termux.com/wiki/Termux-services)

### Some IRC Clients

- ERC is an IRC client for Emacs.
- irssi is an IRC client.
- weechat is an IRC chat client.

### Proot (Run Linux Distributions inside Termux)
Opens possibility to install way more packages, by default very hard or impossible
to install on termux.
- Arch (Thanks to sdrausty)
- Archstrike (just modifies the pacman.conf file)
- Blackarch (just modifies the pacman.conf file)
- Debian (Thanks to sp4rkie)
- Fedora (Thanks to nmilosev)
- Slackware (Thanks to gwenhael)
- Ubuntu (Thanks to neo-oli)
- Alpine Linux (Thanks to Hax4us)
* [Read wiki to learn more](https://wiki.termux.com/wiki/PRoot)

### Termux Related Stuff That might be useful 
- [moxsh-terminal](https://github.com/codecloud-dev/moxsh-terminal) - Glassy Linux terminal for Android with a custom PRoot engine — brings an iOS-smooth Linux experience to your phone.
- [moxsh-plugins](https://github.com/codecloud-dev/moxsh-plugins) - Plugin store & manifest spec for moxsh-terminal — one-tap install ecosystem on Android.
- [Termux-Launcher](https://github.com/amsitlab/termuxlauncher)
- [Termux-WebUI](https://github.com/wcchoi/swell.sh/)
- [Termux-ADB](https://github.com/MasterDevX/Termux-ADB)
- [Atilo (Automated Linux installer for termux)](https://github.com/YadominJinta/atilo)
- [Lazymux (Automated pentesting tools installer for termux)](https://github.com/Gameye98/Lazymux)
- [Graphical Environment(x-11) for termux](https://wiki.termux.com/wiki/Graphical_Environment)
- [Termux Machine Learning](https://github.com/sanheensethi/Installing-ML-In-Termux-Python)
- [codex go (On-device Android Codex CLI + Termux-derived POSIX runtime & background VirtualDisplay AI agent)](https://github.com/chongyangzhang92-hub/codex-go)
- [Verdroid (Android AI agent that drives Termux)](https://github.com/chr243/Verdroid)
-  phpmyadmin
[Read the blog post here](https://parzibyte.me/blog/en/2019/04/28/install-apache-php-7-android-termux/)
- Android as VPS using termux [Read Here](https://dev.to/b3nsh4/android-phone-into-a-vps-hosting-server-hosting-apps-nginx-music-server-and-a-lot-14on)
- [Mexaroot](https://github.com/boy-offi9-inc/mexaroot) - One authenticated daemon linking Termux, proot distros, and your PC: `exec` / `shell` / `push` / `pull` / `status` / `doctor` over one protocol; sessions survive connection drops with output replay
- [hachimia](https://github.com/Buddy-Further/hachimia) - Pure-native Android AI coding workspace reusing ~250 official Termux packages without root or proot via exact 10-character prefix relocation (`com.termux` -> `ha.chi.mia`), `seccomp-enosys.c`, and a `targetSdk 36` exec-shim + glibc loader.
- [GEMUX](https://github.com/skipday-io/gemux) - Native Braun-inspired Android desktop shell and workspace for Termux with embedded `termux-x11`, PTY terminal, Openbox WM controller, and Binder-IPC file manager with `zcrypt` encryption (no root, no VNC).
- [Omni-MCP](https://github.com/skipday-io/omni-mcp) - Self-hosted, zero-build TypeScript MCP server with OAuth 2.1 + PKCE and locked-down reverse SSH tunnels connecting Termux, Linux, macOS, and VPS nodes to AI assistants over HTTPS.
- Termux Dotfiles worth checking out [Click ME!](https://github.com/onlurking/termux)
- [M+62 Tools](https://m62tools.my.id) - Free Termux tutorials with copy-paste commands, plus browser-based developer and crypto utilities.
- [Tapopus](https://github.com/jpkbmmm-hue/tapopus) - One script that installs Claude Code in Termux and lets it operate the phone itself over the phone's own wireless debugging: it reads the screen, taps, types and changes settings. No PC, root optional. In English, Hebrew, Russian and Chinese. MIT.
- [BakaBlocker](https://gitlab.com/YKupriyanov/BakaBlocker) - Rootless Android debloater that is set up from Termux over Wireless debugging, no PC needed. Stops 260+ hidden vendor services in one tap; banking, SMS and system updates keep working.
- [termux-ghost](https://github.com/stonxmg-lang/termux-ghost) - History autosuggestions for Bash, like `zsh-autosuggestions`, written in C as a Bash loadable builtin. Available in TUR: `pkg install tur-repo && pkg install bash-ghost`.
- [Ghostty for Android (ghostty-termux)](https://github.com/batuhantrkgl/ghostty-termux-patches) - Side-by-side Termux clone powered by Ghostty's native `libghostty-vt` engine with Kitty graphics & keyboard protocols, live themes, Command Palette, Find, built-in core `Termux:API` IPC shims, opt-in boot runner, home-screen shortcuts widget, and automatic `proot` wrapping for static Linux ELFs.

### Keyboard Shortcuts
The following shortcuts are available when using Termux with a hardware (e.g. bluetooth) keyboard and also with [hacker's keyboard](https://f-droid.org/en/packages/org.pocketworkstation.pckeyboard/) on most devices:

* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>C</kbd> → Create new session
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>R</kbd> → Rename current session
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>↓</kbd> or <kbd>N</kbd> → Next session
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>↑</kbd> or <kbd>P</kbd> → Previous session
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>→</kbd> → Open drawer
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>←</kbd> → Close drawer
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>F</kbd> → Toggle full screen
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>M</kbd> → Show menu
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>U</kbd> → Select URL
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd> → Paste
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>+</kbd> or <kbd>-</kbd> → Adjust text size
* <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>1-9</kbd> → Go to numbered session
* [Source Termux-Wiki](https://wiki.termux.com/wiki/Main_Page)



### Some aliases that i use:
```
alias a='startarch' # For starting termux arch
alias cls='clear'
alias e='logout'
alias gcl='git clone'
alias h='htop'
alias j='jobs'
alias nano='nano -m' # Enable Touch/Mouse Support in nano
alias p='pwd'
alias q='exit'
alias rf='rm -rf'
alias weather='curl wttr.in/delhi-india' # change the place to yours
alias pst=termux-clipboard-get # paste
alias cpy=termux-clipboard-set # copy
alias open=termux-open # open with external app
```

## Root users(*use at your own risk)

- Fix equalizer not working 
`sudo pkill audiofx`

- Fix other audio related issues
`sudo pkill audioserver`

- Kill a unresponsive app
`sudo pkill app_name`
- Show all saved wifi passwords 
`xml sel -t -v "/WifiConfigStoreData/NetworkList/Network/WifiConfiguration//string/text()" /data/misc/wifi/WifiConfigStore.xml` 
* Make sure you have xmlstarlet installed if not `pkg i xmlstarlet`, Works only on Android oreo maybe?Anyway Try it out!

- List all open ports of your device
`sudo netstat -tulpn`
* Even works without root/sudo on some devices

- Get all battery & usage related stats
`sudo dumpsys batterystats`

- Get the list of all running processes of android
`sudo ps aux`

- Enable write acess to external sdcard
- First install magisk module named [ExSDCard Access Enabler](https://github.com/Magisk-Modules-Repo/ExSDCard)
- Than Restart your device & paste this in termux

```
ln -sf /mnt/media_rw/SDCARDNUMBER ext1sdcard
```

SDCARDNUMBER will be something like this `8982-18F9`
ext1sdcard is now your sdcard with read & write permissions.


### FAQ
[Read The FAQs here](https://wiki.termux.com/wiki/FAQ)

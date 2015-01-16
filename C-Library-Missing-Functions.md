# Missing
Please add any you find to the list and guess a rough priority ordering

- stpcpy
- snprintf
- mkstemp
- getpagesize
- strftime
- cuserid/getlogin/getlogin_r
- termcap
- termlib
- curses (minimal at least)
- locale (even if only C locale actually is supported) - wrap strcmp as strcoll(), null strxfrm etc
- dbm
- define _unlocked versions of stdio as the usual ones (no threads...)
- getmntent etc
- getfsent/getfstype etc
- getline/getdelim
- getloadavg
- strfry


# Other Tasks
Build for 6809

Split float versions of printf etc into a float lib that can be linked before libc, so integer apps only suck in integer support

Stop crt0.s sucking in any of stdio

Why is malloc so bloaty ?

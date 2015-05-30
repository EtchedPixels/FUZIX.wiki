# Missing
Please add any you find to the list and guess a rough priority ordering

- stpcpy _medium difficulty_
- mkstemp _medium difficulty_
- strftime _hard_
- cuserid/getlogin/getlogin_r _hard_
- termcap _hard_
- termlib _hard_
- curses (minimal at least)
- locale (even if only C locale actually is supported) - wrap strcmp as strcoll(), nopping strxfrm etc
- dbm _nopping wrappers are easy, hard work needed for real locales_
- define `_unlocked` versions of stdio as the usual ones (no threads...)   _easy_
- getmntent etc
- getfsent/getfstype etc
- getline/getdelim _medium difficulty_
- strfry _hard to implement right shuffling_


# Other Tasks

Split float versions of printf etc into a float lib that can be linked before libc, so integer apps only suck in integer support

Stop crt0.s sucking in any of stdio

Why is malloc so bloaty ?

C11 support - partial
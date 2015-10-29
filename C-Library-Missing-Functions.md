# Missing
Please add any you find to the list and guess a rough priority ordering

- mkstemp _medium difficulty_
- strftime _hard_
- termlib _hard_
- locale (even if only C locale actually is supported) - wrap strcmp as strcoll(), nopping strxfrm etc
- dbm
- define `_unlocked` versions of stdio as the usual ones (no threads...)   _easy_
- getmntent etc
- getfsent/getfstype etc
- getline/getdelim _medium difficulty_
- strfry _hard to implement right shuffling_
- see Library/ for a list of APIs missing versus SVID2

# Other Tasks

Split float versions of printf etc into a float lib that can be linked before libc, so integer apps only suck in integer support

Stop crt0.s sucking in any of stdio

Why is malloc so bloaty ?

C11 support - partial

Ok, here is what I did to get it working on my fork:

In my xkeysnail/keyszer config:

```py
# create a new modifier, and use the keyboard key F24
Modifier("L_HYPER", aliases = ["LHyper"], key = Key.F24)
LHyper = Key.F24
```

`LHyper` variable is just so I can refer to the key later in modmaps without calling it F24, though sadly this won't work in actual K() macros.

The Modifier line only works on my fork, but you could get by without it but then you might run into the fact that xkeysnail treats regular keys differently than modifiers in many ways.  (combos)  If all you want to do is pass it thru to the OS without binding it to hotkeys it might work just fine with 0.4.0 though.

---

In my Awesome config:

```
# update my Awesome WM to use mod3 (instead of mod4)
modkey = "Mod3"
```

Modkey is the variable I use in all my keybindings.

---

In my .Xmodmap

```
clear mod3
clear mod4
add mod4 = Super_L Super_R
!keycode 194 = Hyper_L Hyper_L
! this is the keycode that xev seems to think kernel 194 is
keycode 202 = Hyper_L Hyper_L
add mod3 = Hyper_L
```

I had to redefine mod4 because Hyper was already there for some reason.  Then I add Hyper_L to `mod3`.

The part that confuses me most is F24 (the key I'm reusing) is 194 to the kernel BUT `xmodmap` seems to wayt 202 (confirmed by using `xev`... There seems to be this offset in what both are calling the "keycode" that I don't understand.

After loading the node Xmodmap now my Hyper key works for all my Awesome WM shortcuts.
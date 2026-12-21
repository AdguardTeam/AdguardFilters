<!-- markdownlint-disable MD013 -->

# Scriptlets: check the arguments before the rule is final

How to choose a scriptlet and check its arguments. A scriptlet rule can pass
the linter and still do nothing: the scriptlet does not apply an argument that
it does not accept. For example, `set-cookie-reload` writes a message to the
log and sets no cookie when the value is not valid.

1. Find the scriptlet in the Scriptlets reference. For a normal scriptlet, use
    [About scriptlets](https://raw.githubusercontent.com/AdguardTeam/Scriptlets/master/wiki/about-scriptlets.md).
    For a `trusted-` scriptlet, use
    [About trusted scriptlets](https://raw.githubusercontent.com/AdguardTeam/Scriptlets/master/wiki/about-trusted-scriptlets.md).
    Fetch a page once, then read only the section of the scriptlet you need.
2. Compare each argument of the rule with the accepted values in that section.
3. If the scriptlet accepts all arguments, write the rule with this scriptlet.
4. If the scriptlet does not accept an argument, find the scriptlet that has
    the same name with the prefix `trusted-`. Write the rule with it when its
    section accepts the argument.
5. Copy the full scriptlet name from the nearest rule for the same site. Do
    not copy only the value.

When you cannot open the scriptlet references, search the checkout for rules
that use the scriptlet. Copy their arguments. Do not invent an argument value.
If no rule uses the scriptlet, check the rule on the page. Say in the answer
that you did not check its arguments.

Example, AdguardTeam/AdguardFilters#249471 (gamingonlinux.com). The consent
cookie of the site needs the value `'yup'`. `set-cookie-reload` accepts only a
number up to 32767 or a word from a fixed list, and `'yup'` is not in the
list. The rule below sets no cookie:

```adblock
gamingonlinux.com#%#//scriptlet('set-cookie-reload', 'gol_youtube_consent', 'yup')
```

The other consent rule of the site already uses the trusted scriptlet. The fix
uses it too:

```adblock
gamingonlinux.com#%#//scriptlet('trusted-set-cookie-reload', 'gol_youtube_consent', 'yup')
```

# Anti-adblock popups: hide the popup when that is enough

A cosmetic rule that hides the popup is enough when the page then works: the
content is unlocked, scrolling works and the popup does not come back.

Neutralize the detector with a scriptlet only when hiding is not enough.
Usually use `set-constant` or `abort-on-property-read`.

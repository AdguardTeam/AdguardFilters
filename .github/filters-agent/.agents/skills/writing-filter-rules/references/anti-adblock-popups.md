# Anti-adblock popups: hide the popup when that is enough

A cosmetic rule that hides the popup is enough when hiding does not break the
page.

Neutralize the detector with a scriptlet only when hiding is not enough.
Usually use `set-constant` or `abort-on-property-read`.

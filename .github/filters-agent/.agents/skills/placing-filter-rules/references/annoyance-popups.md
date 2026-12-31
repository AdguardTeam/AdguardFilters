# Annoyance popups: choose the filter

A more specific annoyance category has priority over the Popups filter. Put a
cookie notice in the Cookie Notices filter. Put a popup that promotes a mobile
app in `AnnoyancesFilter/MobileApp/sections/`.

When no specific category fits, a popup, modal, or overlay belongs in
`AnnoyancesFilter/Popups/sections/popups_specific.txt`, even when it promotes
the site's own product, service, or feature. Do not send it to
`AnnoyancesFilter/Other/sections/self-promo.txt`.

`AnnoyancesFilter/Other/sections/self-promo.txt` is for non-popup
self-promotion, such as banners, cards, and inline blocks.

Hide the popup with a standard cosmetic rule (`##`). Free iOS/Android Content
Blocker does not support CSS tweak rules (`#$#`), so a tweak rule alone does
not hide the popup there. Add a tweak rule only to restore page scrolling.
Check that the page still scrolls and works after the popup is hidden.

Example, #251023 (aksam.com.tr): a floating box promotes the mobile app with a
QR code. It belongs in
`AnnoyancesFilter/MobileApp/sections/mobile-app_specific.txt`.

Example, #250239 (alphasquare.co.kr): the popup belongs in
`AnnoyancesFilter/Popups/sections/popups_specific.txt`, not `self-promo.txt`.
The cosmetic rule hides the modal and the tweak rule restores scrolling:

```adblock
alphasquare.co.kr#$#.warp-modal:has(.promotion-popup-modal) { display: none !important }
alphasquare.co.kr#$#body { overflow: auto !important; }
```

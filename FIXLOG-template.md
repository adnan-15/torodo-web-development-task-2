# Fix log

One row per ticket, in ticket order. Every ticket gets a status, including the ones you do not change.

**Status values:** `Fixed` · `Duplicate of WEB-xxx` · `Won't fix` · `Works as intended`

For `Fixed`, link the commit (open the commit on GitHub and copy its address). For the other statuses, write the reason in the "Root cause" column and leave the commit empty.

| Ticket | Status | Root cause (why it happened) | Fix (file and what you changed) | How you checked | Commit |
| --- | --- | --- | --- | --- | --- |
| WEB-101 | Fixed | The `.page` wrapper had `overflow: hidden`, which masked horizontal overflow instead of resolving it. | `css/style.css` - corrected the page overflow behavior and alert-strip sizing. | Tested the Home and Fares pages at 360px viewport width. Confirm after final retest. | ADD GITHUB COMMIT URL |
| WEB-102 | Fixed | The timetable wrappers used `table-scroll`, while the stylesheet targeted `.table-wrap`. | `timetable.html` - changed the timetable wrapper class to `table-wrap`. | Confirm horizontal scrolling occurs inside each timetable table wrapper. | ADD GITHUB COMMIT URL |
| WEB-103 | Fixed | The menu script ran before the DOM elements were available, and the `aria-expanded` comparison used a boolean instead of a string. | `js/menu.js` and HTML pages - corrected the comparison and moved script loading before `</body>`. | Tapped Menu on mobile view; it opens and closes. | ADD GITHUB COMMIT URL |
| WEB-104 | Fixed | The PDF link used uppercase filename characters, but the live file path is lowercase. | `fares.html` - corrected the PDF link filename casing. | Opened the fare chart link on the live website. Confirm after final retest. | ADD GITHUB COMMIT URL |
| WEB-105 | Fixed | The `.page` wrapper's `overflow: hidden` interfered with sticky positioning. | `css/style.css` - changed `.page` overflow to `visible`. | Scrolled the page and checked that the header remains at the top. Confirm after final retest. | ADD GITHUB COMMIT URL |
| WEB-106 | Fixed | A shared CSS rule forced all service-status badges to use the green background. | `css/style.css` - removed the shared green background and text-color override from `.status-list .badge`. | Check Running, Delayed and Cancelled badges for green, amber and red colors respectively. | ADD GITHUB COMMIT URL |
| WEB-107 | Fixed | The jetty image had a fixed height without preserving its aspect ratio. | `css/style.css` - added `object-fit: cover` to `.jetty-photo img`. | Checked the image at different screen widths. Confirm after final retest. | ADD GITHUB COMMIT URL |
| WEB-108 | Fixed | The Lohapul link target did not match the section ID. | `jetties.html` - corrected the Lohapul section ID to `lohapul`. | Tapped the Lohapul link and checked that it jumps to the correct section. | ADD GITHUB COMMIT URL |
| WEB-109 | Fixed | The Hindi notice did not specify its language for screen readers. | `index.html` - added `lang="hi"` to the Hindi notice section. | Checked the Hindi notice using TalkBack. Confirm after final retest. | ADD GITHUB COMMIT URL |
| WEB-110 | Fixed | The time formatting function did not zero-pad hours and minutes. | `js/next-ferry.js` - used `padStart(2, '0')` to format hours and minutes. | Checked that times display as `07:00` and `06:40`. | ADD GITHUB COMMIT URL |
| WEB-111 | Fixed | The next-ferry calculation used the device's local timezone instead of Indian Standard Time. | `js/next-ferry.js` - used `Asia/Kolkata` to calculate weekday and current time. | Tested with a device timezone different from IST. Confirm after final retest. | ADD GITHUB COMMIT URL |
| WEB-112 | Fixed | The Fares page title was set to `Untitled` and lacked a meta description. | `fares.html` - added a descriptive page title and meta description. | Checked the browser tab title and page metadata. | ADD GITHUB COMMIT URL |
| WEB-113 | Fixed | The timetable had no print-specific stylesheet, causing unwanted elements and cut-off columns in print. | `css/print.css` - added print rules for landscape A4, hiding non-timetable elements, readable tables, repeated headers and page breaks. | Chrome Ctrl+P, Save as PDF; check against `print-spec.md`. Confirm after final retest. | ADD GITHUB COMMIT URL |
| WEB-114 | Duplicate of WEB-101 | No separate sideways scrolling issue was found on the Home page. | N/A | Tested Home page at 360px viewport width; no sideways scrolling observed. | |
| WEB-115 | Won't fix | Internet Explorer 11 is retired and unavailable for standalone testing. Microsoft Edge is available as an alternative. | | Running `iexplore` opened Microsoft Edge instead of Internet Explorer 11. | |
| WEB-116 | Fixed | A Friday-specific filter incorrectly excluded the 05:40 Island Line ferry. | `js/next-ferry.js` - removed the Friday filter that excluded `05:40`. | Verify Friday at 05:20 IST shows the next Island Line ferry at 05:40. | ADD GITHUB COMMIT URL |

## Notes

- Bugs you found that were not in any ticket (optional): None recorded.
- One thing you learned about the browser's developer tools: The responsive device toolbar helps test website layouts at different viewport widths.

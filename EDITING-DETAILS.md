# Editing wedding details

Edit [`wedding-details.json`](./wedding-details.json) to change the invitation copy and event information. The page reads this file at startup; you do not need to edit `src/main.js` for text or wedding detail changes.

The file contains the couple's names and invitation lines, date/time, countdown target, muhurtham label/start/end times, venue and map URL, story text, celebration heading, closing message, Swara attribution/link, and the artwork paths used for the hero, wedding date page, and social preview.

Keep `wedding.dateTime` as an ISO date/time with a timezone offset. Update `dateLong`, `dateShort`, `dateCaps`, `weekday`, and `time` to match it so all displayed date formats stay consistent. To change the hero art, update `artwork.hero`; keep the new image's blank text panel in the same approximate location, since the overlay is positioned for the supplied portrait painting.

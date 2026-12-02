LLF v35 - Round check (catches checklists filled in one place)

HOW IT WORKS
The app records (1) the time of every first reading and (2) one GPS point for each equipment, taken when the person types its first reading. At Submit these go to the sheet, which checks:
  FAST          first and last reading are closer than "Minimum fill minutes" (default 20)
  DID NOT MOVE  all GPS points of the checklist are within "Minimum GPS spread m" (default 25 m) of each other
  NO GPS        location was not shared (permission refused or GPS off)
  OUTSIDE SITE  GPS points outside the site circle (only if you fill "Site GPS ..." in Settings)
  NO TIMING     the phone still runs an old app version
A flagged checklist sends an email + Telegram "LLF ROUND CHECK ..." and shows a red note in the Verify and Approval tabs, so the verifier can Return it. Every checklist gets a "Round check" line (new last column of the Reports tab). Corrected (returned) reports are not checked.

PHONES MUST ALLOW LOCATION: the first time a person types a reading, the browser asks for location. They must press Allow. Tell everyone before you start.

STEPS
1. Apps Script: replace all code with Code-v35.gs. Save.
2. Run setupExtras once (adds the new Settings rows and the new Reports column).
3. Deploy > Manage deployments > pencil > Version: New version > Deploy.
4. GitHub repo llf: upload index.html and sw.js (replace). Open the app twice on each phone.
5. Optional: in Settings fill "Site GPS IESS / MESS / PESS" as latitude,longitude,radius-in-metres (right-click the plant in Google Maps to copy the point), for example 20.9100,85.1100,600.

TUNING (Settings tab): if real rounds get flagged DID NOT MOVE, lower "Minimum GPS spread m"; if the plant is large and people still fake, raise it. Indoors GPS can be 20-100 m off, so judge by patterns over several days, not one checklist.

LIMITS: a person can still fake GPS with special apps, or walk the round without checking the equipment. For proof at each machine, QR stickers are the strongest option (scan before entering readings). Say if you want that next.

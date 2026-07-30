# Nearby Police Incidents

TheBrief now includes a battery-conscious public police-incident feature based on the official Norwegian Police **Politiloggen API**, presented as **Max**'s report - the 7th analyst character (a police shield badge, placed after Anja in the Assistants list).

## Default behavior
- Municipality: Ringerike (editable in Settings)
- All public Politiloggen categories enabled by default
- English category names, full translated text, and exact date + time throughout
- Norwegian incident text is translated online to English; the original Norwegian is retained where relevant
- Reports live under Max in the Assistants tab (not on the main dashboard) - his screen is titled "<Municipality> Police Report" and shows up to 20 incidents, newest first
- A background WorkManager check runs about every 15 minutes - the fastest periodic interval Android's WorkManager allows at all (anything requested shorter is silently clamped to 15 minutes by the OS) - whenever network is available and battery isn't critically low. This is the closest a plain installable APK can get to "instant" without a server-side listener pushing through Firebase, which would need the app owner's own hosting/credentials (see PUSH_SETUP_REQUIRED.md for why that can't be baked into a public ZIP). Android's Doze mode can still occasionally delay an individual run further, especially with the screen off for a long stretch.
- New incidents trigger a heads-up push notification (own "Nearby Police Incidents" channel, same high-priority treatment as custom weather alerts) and automatically show up in Max's report next time it's opened - no manual refresh needed. The dashboard's top status bar also shows a small 🛡️ icon next to the online/weather-alert icons whenever there's a new report the notification hasn't already covered; tapping it opens Max's full report and clears the icon.
- This all runs automatically after the app has been opened once following install (Android requires that one first launch before it will let any app register background work or notification permission - there's no way around that at the OS level) and keeps running in the background from then on, surviving reboots.
- The first background run establishes a baseline so installing/updating the app does not generate a flood of notifications for old incidents.

## Categories
Events, Fire, Animals, Burglary, Rescue, Public order, Missing person, Maritime incident, Vandalism / property damage, Traffic, Theft, Accident, Violence, Weather, Other incidents.

## Important limitation
Politiloggen is a **public operational log**, not a live feed of every 112 call. Police may omit, delay, generalize, or update incidents for operational, privacy, or security reasons.

## Official source and attribution
The data is from Politiet / Politiloggen and is licensed under the Norwegian Licence for Open Government Data (NLOD) 2.0. The app includes visible attribution and a link to Politiloggen as required by the official usage guidance.

Official API: https://api.politiloggen.politiet.no/
Official public log: https://www.politiet.no/politiloggen

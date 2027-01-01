# peninsula.repair

A one-page community calendar of repair, maker, reuse and eco events on the SF Bay Peninsula. It's run by **Repair Café of the Peninsula** (RCP), a free monthly repair event in San Carlos (https://repaircafepeninsula.org/). The site is owned by RCP's organizer.

The site should feel like a local, hand-made community map. It should not look like RCP's own site or like a generic AI-made landing page.

## Files

- `index.html`: the map (home page). Inline CSS and JS, Google Fonts only, no build step and no dependencies.
- `regular-service.html`: the Regular Service page (see below). Its tokens, base styles, masthead and switch are copied from index.html; keep them in sync.
- `data.js`: all listings (`STOPS`, `KINDS`, `EVENTS`, `ORGS`, `SEWING`), loaded by both pages as a plain script. Don't add more pages or files unless the owner asks.
- `CLAUDE.md`: this file.

- `favicon.svg`: the two-bar mark, a short blue Coast & Hills bar beside a longer orange Bayside bar on a paper tile, with dark-mode colors built in. The header logo in index.html uses the same shape (blue bar shorter). Keep the two in sync.
- `CNAME`: the custom domain for GitHub Pages. Keep it as `peninsula.repair`.
- `og-image.png`: the 1200×630 social share card (Open Graph and Twitter tags in the `<head>` point to it by absolute URL). It shows the two-bar mark, the wordmark, the headline "Keep the Peninsula running." and a short two-line route on paper, with a mono strip reading "Repair · Make · Grow · Outdoors · Cleanup" and "Daly City → Mountain View". It was rendered from a one-off HTML page with Playwright using the site's fonts and light-mode tokens. If the headline, mark or colors change, re-render it to match.

## Hosting

- **GitHub Pages** from the public repo https://github.com/maxpereira/peninsularepair, branch `main`, root folder. Live at https://peninsula.repair (HTTPS enforced). DNS: apex A records point to GitHub's 185.199.108–111.153, and `www` is a CNAME.
- **Deploying = pushing to `main`.** The site rebuilds in about a minute. Only commit and push when the owner asks, and check the page in the preview first.

## Concept: "The Fix-It Line"

The page is a **transit-style route map of the Peninsula**. Scrolling the page is riding the line south. The owner is very happy with this concept, so keep it and build on it rather than replacing it.

- **Headline:** "Keep the Peninsula running." (orange period). It was chosen to cover repair, garden, nature and cleanup events, and to echo the transit theme. Don't go back to a repair-only slogan.
- **Strip map (hero):** a small horizontal map of the whole line, like the ones above train doors: north on the left, south on the right, Coast & Hills on top, Bayside below, with the Daly City interchange pill and the Mountain View buffer. Stops with upcoming events get a bold ink ring and name; empty stops are small and muted. Clicking a stop jumps to that town on the map and highlights its events. Under it, a "Next stop" line shows the soonest event and jumps to it. It is all generated from `STOPS` and `EVENTS`, so never edit it by hand. (It replaced an amber split-flap "departure board"; the owner preferred keeping the hero on the Fix-It Line itself.)
- **Two lines, running north to south:**
  - **Coast & Hills** (blue, left rail): coast and hill towns.
  - **Bayside** (orange, right rail): bayside towns.
- **Daly City** is the interchange where both lines meet (pill-shaped marker). **Mountain View** is the end of the line (buffer bar).
- **Stops are towns.** Events hang off their town as timetable rows: a big monospace date, a type tag, the title, time and venue, a note, and a "Details from the organizer ↗" link.
- **Empty stops stay on the map** in a muted style with "Host something here →". They invite submissions and keep the geography readable.
- **Highlight buttons** (Fix / Make / Grow / Outdoors / Cleanup) dim the events that don't match. They don't hide anything, so the map keeps its shape.
- **"End of the line. Unless you add a stop."** is the submission call to action. Next to it, a ticket-stub box credits RCP as the operator. The newsletter signup that sat below it is commented out in the HTML for now.

### Visual rules

- **Fonts:** Overpass (based on US highway signage) and Overpass Mono, nothing else.
- **Colors:** use the tokens on `:root`. `--bay` is orange, `--coast` is blue, `--amber` is the highlight flash when you jump to an event. Dark mode is defined both under `prefers-color-scheme` and under `[data-theme="dark"]`; add any new token to both.
- **Background:** a faint map-grid on paper.
- **Shapes:** heavy ink rules (3px) between sections, small 3px corner radius.
- **Avoid:** emoji, gradients, drop-shadow card grids, pill-shaped soft buttons, stock illustrations. Those made earlier drafts look AI-generated.
- **Tone:** plain, warm, local. Keep transit wordplay light: "stop", "line", "departures", "end of the line".
- **Layout:** must work at 375px wide (rails shrink there) and in dark mode. Respect `prefers-reduced-motion` (jumps don't smooth-scroll and the highlight flash is skipped).

## Regular Service page

`regular-service.html` (live at https://peninsula.repair/regular-service) lists the groups that run repair on a schedule, as opposed to the dated departures on the map. Subhead: "The repair groups that run on a schedule." Both pages have a Map / Regular service switch in the masthead (its own full-width row on phones), and the map's strip has a "Missed it? See regular service →" link.

- **Service cards** (from `ORGS`), grouped into "Repair cafés & clinics" and "Bikes": a mono route-code badge, a line-colored band down the left edge (split blue/orange for groups that move along both lines), then Runs, Calling at (towns north to south, linking to the map stop), Where, Takes, Leave home, Bring.
- **Next departure** on each card is the group's soonest upcoming event in `EVENTS` with a matching `org`, linking to that row on the map (`index.html#ev-…`, which jumps there and flashes it). Without one it says dates are on the organizer's site.
- **Sewing & mending hours** (from `SEWING`): a timetable grid of libraries × Mon–Sun with today's column marked. Under 860px it becomes a list of the next seven days, starting today, sorted by start time.
- The Stanford Repair Café was left off on purpose (no current dates found).

## Data model (in `data.js`)

### `STOPS`: ordered north to south

```js
{ id: "sancarlos", name: "San Carlos", line: "bay" }   // line: "coast" | "bay" | "both"
```

Current order: Daly City (both), Pacifica (coast), South San Francisco (bay), Burlingame (bay), Half Moon Bay (coast), San Mateo (bay), San Carlos (bay), Redwood City (bay), Woodside (coast), Portola Valley (coast), Menlo Park (bay), Palo Alto (bay), Mountain View (bay).

- **Adding a town:** insert it by **latitude**. Coast/ocean and Skyline/hill towns (Montara, El Granada, La Honda, Los Altos Hills…) go on `coast`. Bayside and El Camino towns (Millbrae, Belmont, Foster City, East Palo Alto, Atherton…) go on `bay`.
- **Rails draw themselves:** each line runs from its first stop to its last, so ordering is all that matters.
- **Endpoints:** Mountain View must stay the last stop (the buffer marker is drawn on the last row). If a stop is added south of it, the buffer moves automatically.

### `KINDS`

`fix` (repair cafés, fixit clinics, mending, bike repair), `make` (maker/build workshops), `grow` (garden, compost, seeds, planting), `outdoors` (guided nature walks, tides, open space), `cleanup` (beach, creek and park cleanups). A highlight button only appears if at least one upcoming event uses that kind. Add a new kind only if events don't fit the existing ones.

### `EVENTS`

```js
{ stop: "sancarlos", kind: "fix", date: "2026-11-21", end: "2026-11-23" /* optional, multi-day */,
  time: "3–6pm", title: "…", org: "rcp" /* optional, an ORGS id */, venue: "Venue name, street address",
  note: "One or two short sentences: what to bring, registration, limits.",
  url: "https://organizer-page" }
```

- **Dates** are local `YYYY-MM-DD`. Events whose `end || date` is before today are hidden automatically, so old entries can stay but should be pruned now and then.
- **Times:** short lowercase style with an en dash (`10:30am–12:30pm`, `noon–2pm`, `9–11am`).
- **Venue:** the place name, then the street address. Leave out the city, because the stop already says it.
- **`url`** must point to the organizer's own page for that event whenever possible. A news roundup is only a fallback.
- **`org`**: set it on events run by a group in `ORGS` so the event shows as that group's next departure.
- **Event ids** are `ev-<date>-<stop>-<kind>` (`eventId()` in data.js), so links from the Regular Service page stay stable.

### `ORGS` and `SEWING`

- `ORGS`: `{ id, code, section: "repair" | "bikes", line, name, runs, calls, where, what, takes, not, bring, url }`. `calls` lists towns north to south: a `STOPS` id, or `{ name, line }` for a town not on the map (Millbrae, Foster City).
- `SEWING`: `{ town, line, stop?, title, venue, slots: [[day, time, note?]], note?, url }`, with `day` as `mon`…`sun`.
- Check these on every refresh like events. Library times change; the county's list of sewing programs was out of date in Nov 2026 (Half Moon Bay, Millbrae and San Mateo differed from the library calendars), so trust each library's own calendar. Change the "Regular service last checked" date in that page's footer.

## Keeping events accurate (most important)

- **Only list real events confirmed from a source.** Never invent or guess dates, times or venues. If a detail is unknown, say so in `note` (e.g. "Check tide tables") or leave the event out.
- **After updating, change the "Listings last checked" date** in the footer.
- **When sources conflict, note it** in `note` and tell the owner (e.g. the Half Moon Bay cleanup meeting spot differed between sources).
- **Geographic scope:** San Mateo County, plus Palo Alto, Mountain View and Stanford-area Santa Clara County. San Jose, Sunnyvale and beyond are out of scope, even when the same organizer runs them.
- **Fit:** events must be free or low-cost community events about repair, reuse, making, gardening/compost, nature or cleanups. No commercial sales events, and no generic finance or real-estate seminars.

### Where to look for events

**Always check every source below on every refresh, and then look for more.** Never stop after the first few, and never skip one because it is slow or blocks automated fetches. If a source fails (403, bot check, empty page), try another route: its individual event pages, a web search for its dates, or the browser. If it is still unreachable, say so in the summary to the owner rather than silently leaving it out. After the listed sources, run extra searches for new organizers and events in scope (repair cafés, fixit clinics, mending, bike repair, maker workshops, compost and garden talks, nature walks, creek and beach cleanups, city and library calendars, Midpen preserves in San Mateo County) and add good new sources to this list.

- **Repair Café of the Peninsula:** https://repaircafepeninsula.org/ (read the live homepage; the next event is shown at the top). Monthly, San Carlos, Callis & Elaine Community Center, 1336A Arroyo Ave.
- **San Mateo County Fixit Clinics:** https://www.smcsustainability.org/events/categories/fixit-clinics/ and the full calendar at https://www.smcsustainability.org/events/
- **Repair Café Silicon Valley:** https://repaircafesv.org/2026/ (only list its Palo Alto and Mountain View dates). Change the year in the URL each year.
- **Pacific Beach Coalition** (Pacifica and Half Moon Bay cleanups): https://www.pacificbeachcoalition.org/calendar-2026/ (its embedded Google Calendar now asks for a sign-in and there is no calendar-2027 page; each cleanup's own page lists its 2027 dates). Half Moon Bay cleanups are usually the last Saturday of the month, 9–11am.
- **Midpen open space guided activities:** https://www.openspace.org/events
- **Palo Alto Online / The Almanac "home & garden events" roundups:** published every few weeks, good for discovery. Link to the original organizer when you can.
- **UC Master Gardeners (Santa Clara County):** https://ucanr.edu/site/uc-master-gardeners-santa-clara-county. Many sessions are in San Jose (out of scope), so check the venue.
- **Burlingame Public Library programs:** https://burlingame.libcal.com/ (repair cafés, mending, swaps)
- **Bay Area repair directory:** https://www.cultureofrepair.org/community-repair-events/ (it's often stale, so use it to find organizers, not dates)
- **RethinkWaste events:** https://rethinkwaste.org/events/ (Cloudflare blocks WebFetch, curl and the browser; its iCal feed https://rethinkwaste.org/?post_type=tribe_events&ical=1 loads)
- **Silicon Valley Bicycle Exchange:** https://bikex.org/ (community bike shop moving from Palo Alto to 2450 Charleston Rd, Mountain View, in Nov 2026; its Eventbrite page may still show the old address, so confirm the venue before listing repair nights)
- **San Bruno Mountain Watch:** https://mountainwatch.org/upcomingevents (Brisbane and South San Francisco workdays, guided hikes and Colma Creek walks)
- **Grassroots Ecology:** https://www.grassrootsecology.org/event-calendar (restoration workdays in Palo Alto and Mountain View; Los Altos Hills ones are off the map).
- **Save The Bay:** https://savesfbay.org/ (Palo Alto Baylands nursery and plantings, Mountain View A2W Pond).
- **Environmental Volunteers:** https://www.environmentalvolunteers.org/events/ (Palo Alto Baylands walks).
- **Peninsula Open Space Trust:** its own site blocks bots; use its Eventbrite organizer page.
- **San Mateo County Bird Alliance** (formerly Sequoia Audubon) field trips; registration on Eventbrite.
- **UC Master Gardeners of San Mateo & SF:** https://ucanr.edu/upcoming-group-events/15112 (WebFetch gets 403; the browser works).
- **Fresh Approach:** https://www.freshapproach.org/events/ (East Palo Alto and San Mateo compost hubs and garden workdays).
- **Gamble Garden:** https://www.gamblegarden.org/events/
- **Library event calendars for mending and sewing classes:** San Mateo County Libraries (https://smcl.bibliocommons.com/v2/events), Palo Alto (https://paloalto.bibliocommons.com/v2/events), Mountain View (https://mountainview.libcal.com/).
- **Menlo Park citywide calendar:** https://www.menlopark.gov/Citywide-calendar
- **California Coastal Commission king tides:** https://www.coastal.ca.gov/kingtides/ (dates and local walks).
- **San Mateo County Parks:** https://www.smcgov.org/parks/parks-events, plus its Eventbrite organizer pages https://www.eventbrite.com/o/8207188966 (bird hikes, programs) and https://www.eventbrite.com/o/40582270183 (volunteer stewardship workdays).
- **Canopy:** https://canopy.org/events/ (tree planting and care in Palo Alto, Menlo Park, East Palo Alto and Mountain View; some sites are only given after signup).
- **Menlo Park Library** talks and Belle Haven "Library Makes" show on the city calendar; WebFetch sees only page 1, so page through it in the browser. Its Meetup group (https://www.meetup.com/menloparklibrary/events/) is easier to read.
- **Redwood City Library special events:** https://redwoodcity.libcal.com/calendar/specialevents?cid=20088&t=m&d=YYYY-MM-01&cal=20088 (Playwright works; makerspace and Master Gardener programs, even though redwoodcity.org blocks bots).
- **Burlingame city calendar:** https://www.burlingame.org/calendar (library sewing lab and classes).
- **CNPS Santa Clara Valley chapter:** https://www.cnps-scv.org/events/calendar (fountain thistle work parties in San Mateo; weekly Edgewood weed warriors, whose meeting spot is emailed only after signup, so they're left off; most other events are in San Jose).
- **Friends of Edgewood:** Eventbrite organizer page https://www.eventbrite.com/o/friends-of-edgewood-natural-preserve-3011937000 (docent hikes in Redwood City).
- **CuriOdyssey:** https://curiodyssey.org/events-calendar/ (free marsh hikes at Coyote Point, San Mateo).
- **Stanford Educational Farm:** https://events.stanford.edu (search "Educational Farm"; Saturday volunteer mornings, listed on the Palo Alto stop). farm.stanford.edu blocks fetches.
- **Coastside Land Trust:** https://www.coastsidelandtrust.org/events (Wavecrest walks in Half Moon Bay; check that dates are for the current season, as old pages linger).
- **Sea Hugger** (Half Moon Bay beach cleanups): https://www.seahugger.org/events. Usually 2nd Saturday at Poplar Beach and 4th Saturday at Dunes Beach, 10am–noon. Its events JSON (https://www.seahugger.org/events?format=json) is faster; times there are UTC.
- **Pacifica Land Trust:** https://www.pacifica-land-trust.org/projects/pedro-point-headlands/pph-volunteer/ (Pedro Point Headlands workdays, 4th Sunday 10am–1pm, none in December; curl and WebFetch now get 403, but Playwright works).
- **South San Francisco Sign Hill Stewards:** Eventbrite series https://www.eventbrite.com/e/sign-hill-stewards-habitat-restoration-tickets-1228033654719 (every other Saturday, 9am–noon; only list dates the page shows).
- **Santa Clara Valley Bird Alliance:** https://scvbirdalliance.org/event-calendar (free bird walks; only list Palo Alto, Stanford and Mountain View trips).
- **Daly City city calendar:** https://www.dalycity.org/calendar.aspx (library Fixit Clinic and programs; it can disagree with the SMC Sustainability times).
- **Surfrider San Mateo County:** https://smc.surfrider.org/events-calendar (the events page loads empty; use its linked public Google Calendar and the volunteer.surfrider.org signup pages for coastside beach cleanups).
- **SFPUC Peninsula Watershed trail outings:** https://webapps.sfpuc.org/trails (free docent-led Fifield-Cahill Ridge hikes and rides from Cahill Gate, Hwy 92 at Skyline; listed on Half Moon Bay; skip ones with 0 spots).
- **San Mateo Public Library (Hillsdale/Main):** https://sanmateopublic.libcal.com/ (its search doesn't filter; the day list `ajax/calendar/list?c=-1&date=YYYY-MM-DD&perpage=100` with header `X-Requested-With: XMLHttpRequest` works).
- **BiblioCommons API** for SMCL and Palo Alto library events, faster than the web UI: `https://gateway.bibliocommons.com/v2/libraries/{smcl|paloalto}/events/search?q=…`.
- **UC Master Gardeners Santa Clara group list:** https://ucanr.edu/upcoming-group-events/15347 (fuller than the site homepage; only Palo Alto and Mountain View venues, e.g. Rinconada Library, are in scope).
- **UCCE Santa Clara Home Composting Education:** https://ucanr.edu/county-office/ucce-santa-clara-county/community-workshops-your-neighborhood (free compost and worm-bin workshops, some in Palo Alto and Mountain View; WebFetch gets 403, Playwright works; 2027 dates are posted, first in-scope ones Feb 27 Mountain View Library and Apr 10 Lucie Stern, Palo Alto).
- **Events APIs (The Events Calendar), faster than the web pages:** Fresh Approach `https://www.freshapproach.org/wp-json/tribe/events/v1/events?start_date=…&per_page=100`, Gamble Garden and CuriOdyssey (same path). Stanford: `https://events.stanford.edu/api/2/events/search?search=Educational%20Farm&days=180`.
- **Canopy calendar:** the events page is a JS calendar; its month grid loads from `canopy.org/wp-admin/admin-ajax.php` with `action=simcal_default_calendar_draw_grid` (calendar ids 18044 and 18055; `canopy.org/events/` redirects, so use `curl -L`).
- **Environmental Volunteers tribe API:** `/wp-json/tribe/events/v1/events`, fast, and it carries Palo Alto Baylands closure notices.
- **Don Edwards SF Bay NWR:** Eventbrite organizer page https://www.eventbrite.com/o/6363846263 (only the Menlo Park / Ravenswood walks are in scope).
- **San Bruno Public Library** (city calendar https://www.sanbruno.ca.gov/Calendar.aspx, Social Stitch and makerspace): San Bruno isn't a stop yet; ask the owner before adding it.
- **Friends of San Pedro Valley Park** (Pacifica): https://friendsofsanpedrovalleypark.org/ (tribe API at `/wp-json/tribe/events/v1/events`; trail work 2nd Saturdays, habitat restoration 3rd Saturdays, forays and walks).
- **Pacifica Gardens:** https://www.pacifica-gardens.org/ (community garden workdays on Saturdays 10am–2pm, March to early December).
- **San Mateo Arboretum Society:** https://sanmateoarboretum.org/classes-events/ (seminars at the Kohl Pumphouse and Central Park rose garden volunteer days; registration on qgiv, whose dates have been more reliable than the site's).
- **Flows to Bay** (SMC water pollution prevention program) calendar, for discovery only: `https://flowstobay.org/wp-json/tribe/events/v1/events?start_date=…&per_page=100`. Some dates are generated from patterns and have disagreed with organizers (Sign Hill, HEAL Project farm days), so confirm on the organizer's page.
- **South San Francisco library calendar:** https://www.ssfca.gov/Departments/Library/Library-Calendar (curl gets 403; Playwright works; yarn meetups, junk journals, Mending Hour).
- **Silicon Valley Bicycle Exchange calendar feed:** the public Google Calendar behind bikex.org/volunteer/calendar (`9sf80omrkjur88lurfqtdhsmgs@group.calendar.google.com`) lists repair nights months ahead.
- **CityTrees** (Redwood City street and school tree plantings): https://citytrees.org/planting-pruning-events/ (a POINT widget; event pages on dash.pointapp.org open in Playwright; the site is only given after signup).
- **Golden Gate National Parks Conservancy:** https://www.parksconservancy.org/events (Mori Point and Milagra Ridge workdays in Pacifica, Rancho Corral de Tierra near Montara; often around MLK Day; filter by park).
- **Fixit Clinic public Google Calendar** (`tvb554o4bdds5lk9g6692d1svc@group.calendar.google.com`, found via cultureofrepair.org): lists SMC Fixit Clinics and partner events. Some entries come from repeating rules (e.g. RCP "4th Saturday"), so only list dates the organizer confirms.
- **Library sewing hours:** San Mateo County Libraries (https://smcl.bibliocommons.com/v2/events?q=sew, filter by location), San Mateo Public Library (https://sanmateopublic.libcal.com/, search "sewing"), Redwood City Library makerspace (https://www.redwoodcity.org/departments/library/makerspace, blocks automated fetches), South San Francisco (https://www.ssfca.gov/Departments/Library/Services/Adults-Seniors). The county's overview is at https://www.smcsustainability.org/climate-change/sustainability-academy/fixit-clinic/ but it lags behind the libraries.
- **California State Parks events feed** (First Day Hikes, Año Nuevo restoration workdays, Half Moon Bay State Beach, Portola Redwoods): `https://services2.arcgis.com/AhxrK3F6WM8ECvDi/arcgis/rest/services/CSP_Events_v1.2_Public/FeatureServer/0/query?where=county='San_Mateo'&outFields=*&resultRecordCount=2000&f=json`. Skip entries with `status: "Pending"`. Signups are on SantaCruzStateParks.as.me (Acuity; Playwright works); Año Nuevo workdays are listed at https://www.parks.ca.gov/?page_id=31963; California State Parks Foundation shifts are on volunteer.calparks.org (Playwright).
- **The Foster Museum** (Palo Alto): https://www.thefoster.org/natural-journaling (nature-journaling field trips at the Baylands, booked through Acuity).
- **OneShoreline** (https://www.oneshoreline.org/): occasional Colma Creek cleanups in South San Francisco (Mar, May, Sep in 2026).
- **Eventbrite shortcuts:** organizer feed `https://www.eventbrite.com/api/organizer-profile/organizers/{id}/events/?page=1&pageSize=100` (POST 16833999867, SMC Bird Alliance 33708637219, Midpen 12769299752); series dates with sold-out status `https://www.eventbrite.com/api/v3/series/{seriesId}/events/?time_filter=current_future&expand=ticket_availability,venue&page_size=50` (SVBE youth 1990448633444, women's 1095367376309, co-ed 1109532484529); each event page's HTML has `"salesStatus":"sold_out"` when full.
- **More fast feeds:** Grassroots Ecology `https://www.grassrootsecology.org/event-calendar?format=json`; SCV Bird Alliance `https://scvbirdalliance.org/event-calendar?format=json&month=december-2026`; Surfrider SMC Google Calendar iCal `c_462f51fcfdd4ad36227b28ed7b3d7cd4062fe41ddf9b8c5d7ff8a433a34c6164@group.calendar.google.com`; the LibCal day-list endpoint also works for Burlingame, Mountain View and Redwood City (`c=20088`).
- **City of Half Moon Bay beach cleanups calendar:** https://www.halfmoonbay.gov/Calendar.aspx?view=list&year=YYYY&month=M&CID=43 (permitted Sea Hugger and Pacific Beach Coalition cleanups, often posted before the organizers' own pages).
- **Elkus Ranch volunteer days (UC ANR, Half Moon Bay):** https://ucanr.edu/node/170149 and nearby event pages (monthly Saturdays 9am–noon, 1500 Purisima Creek Rd; registration required).
- **Stanford farm sessions** are easiest to read from the Eventbrite series API (series 161967002665); the events.stanford.edu farm search no longer returns them.
- **Daly City library iCal feed:** https://www.dalycity.org/common/modules/iCalendar/iCalendar.aspx?catID=22&feed=calendar (faster than the calendar page).
- **Menlo Park Library events list:** https://www.menlopark.gov/Government/Departments/Library-and-Community-Services/Events (easier than the citywide grid, which hides overflow items; Playwright).
- **BiblioCommons tip:** search results come back in a different order on each page, so query one day at a time (`startDate=endDate=YYYY-MM-DD`) to catch everything.
- **Grassroots Ecology Eventbrite organizer feed:** `https://www.eventbrite.com/api/organizer-profile/organizers/13204994414/events/?page=1&pageSize=100` lists Palo Alto, Menlo Park, Portola Valley, Redwood City and Mountain View Shoreline workdays that its `?format=json` calendar misses. Many go on sale only a couple of weeks ahead.
- **Friends of San Pedro Valley Park habitat restoration (3rd Saturdays):** Eventbrite series `https://www.eventbrite.com/api/v3/series/1254722220939/events/?time_filter=current_future` (not in their tribe API).
- **City of San Mateo Team Up to Clean Up:** https://cityofsanmateo.galaxydigital.com/need/detail/?need_id=1348852 (monthly Saturday 9–11am litter pickups, spot emailed before; curl works, WebFetch gets 403).
- **MLK Day of Service discovery:** Oshman Family JCC Mitzvah Day (https://www.paloaltojcc.org/mitzvah-day) and Youth Community Service (https://www.youthcommunityservice.org/mlk2027) list Palo Alto and East Palo Alto projects; confirm on each partner's signup.
- **CityTrees POINT API** (when the widget fails): `https://pointapp-8f268.appspot.com/api/v1/shared/frames/events?token=8e65746b-e0c8-4dc6-86f7-63789a560fb6&page=1&size=50`.
- **SMCL seat status:** in the BiblioCommons API, `isFull` and `registrationWindow` sit on the event entity itself, not in its `definition`.
- **Paging the Menlo Park and South San Francisco calendars** (Granicus, Playwright): on Menlo Park click the numbered page links one at a time; on ssfca.gov set the page `<select>` and click "Go". Clicking "Next" stalls after page 2 on both.
- **Finding newly posted BiblioCommons events:** the first 8 hex digits of an event id are its creation time (Unix seconds), so sort by id to see what was added since the last refresh. A day with no events (holiday closures) returns no `entities`.
- **Surfrider SMC signups:** the list is a Golden widget, https://widget.goldenvolunteer.com/#list/t_osswap7xNgAWlT4Wds10offmQ-0h&showAllTimeslots=true (Playwright), with a `volunteer.surfrider.org/timeslots/…` link per cleanup.
- **"Also …" dates in notes disappear** once the event they sit on has passed, so give the remaining dates their own entry.
- **Silicon Valley Bicycle Exchange signups moved off Eventbrite** (Dec 2026): its Eventbrite pages say registrations there won't be accepted. Trust the shop's Google Calendar feed, including `RECURRENCE-ID` entries, which mark a moved night (e.g. co-ed Jan 18 → Jan 25, 2027).
- **Paging tips (Dec 2026):** Menlo Park: click `a.page-link` with the exact page number, then wait for "Page N of" to appear (each click reloads the page). Elkus Ranch 2027 volunteer days are at ucanr.edu/node/170150 to 170153 (Feb 20, Mar 20, Apr 17, Jun 19; none in January).
- **BiblioCommons result ids** are in `events.results` and the full records in `entities.events`.
- **Repair Café Silicon Valley dates:** the `/2026/` archive shows no dates for newer posts; open each post for its date (there is no `/2027/` archive yet). In scope so far: Jan 31, 2027 Mountain View Senior Center and Mar 14, 2027 Museum of American Heritage, Palo Alto, both 11am–3pm.
- **Repair Café Silicon Valley posts API:** `https://repaircafesv.org/wp-json/wp/v2/posts?per_page=15&_fields=date,link,title` lists new event posts (open each for its date); the homepage "Upcoming Events" block shows the next six.
- **SVBE private shifts:** the feed's Sunday "Youth Repair Event (YMSL, NCL, and BTC volunteers only)", 1st-Saturday BYOB Day and 3rd-Saturday Quality Control Jam are for partner groups or existing volunteers; don't list them.
- **SMC Sustainability:** the Fixit Clinics category page can say "no events" while the main /events/ list still shows a clinic, so check both.
- **Not stops yet (ask the owner before adding):** Colma (SMC Bird Alliance walks at Cypress Lawn, 1370 El Camino Real); Belmont Library (Crochet Corner, Maker Hangout) and Atherton Library (sewing classes, Maker Exploration) run regular making and sewing programs.

## Placeholders and open items

- **Email address:** the page shows only `events [at] peninsula [dot] repair` (submission box and footer), and it isn't confirmed to exist. To keep it away from spam scrapers it is drawn as SVG paths (the `#addr` symbol near the footer, Overpass Mono glyphs) with no `mailto:` link and no plain text. Never add the address to the page as text or a link; if it changes, regenerate the paths.
- **Newsletter form:** hidden (wrapped in an HTML comment in the RCP box). It doesn't save anything; it only swaps in a thank-you message and needs to be connected to the owner's mailing list provider before it comes back.
- **"Today" tag:** this is date-based only, so an event earlier today still shows "Today" after it has ended.
- **Not set up:** analytics and a PNG apple-touch-icon (iOS doesn't use SVG icons for home-screen shortcuts).

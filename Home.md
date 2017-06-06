Welcome to the rivers.org.nz wiki!

## Drupal 6 Migration progress

* image (see file) 646
* ~~gauge~~ 9 (won't migrate)
* ~~section~~ 323
* ~~section comment~~ 257
* ~~article~~ 197
* book 22
* ~~event~~ 741
* ~~issue~~ 10
* ~~link 267~~ (won't migrate)
* ~~media_release~~ 17
* ~~page~~ 34
* rivers_slide (for homepage slideshow)
* ~~story~~ 694
* ~~submission~~ 8
* ~~forum topic~~ 2,869
* forum comment 4,759
* ~~Users~~ 9,831
* ~~Files~~ 142,626 (though image derivatives should be skipped)

* ~~News archive (/news), news block~~
* Forums (/forum) - ~~Buy, Sell & Swap; Access, Touring & Hazards; Off the water etc.~~
  * Display file attachments on forum topic
  * Upload pictures on comment & display
  * Comment notification to posters when new comments added to thread.
  * Flag as inappropriate
  * Forum topics block
  * Auto-delete of Buy, Sell & Swap posts after 3 months.
* River database (/nz)
  * ~~Section content type with fields for Name, Alternate Name, Region, Tags, River Name, Class (Portage), Level, Gauge, Length, Gradient, Time, Put in, Take out, Shuttle, Maps, Character, Hot tip, Description, History, Upstream of, NZWW Edition, Credits, Rating.~~
  * ~~URLs filter sections by Country, Region, River (e.g. /nz, /nz/west-coast, /nz/west-coast/waitaha, /nz/west-coast/waitaha/morgan-gorge)~~
  * ~~Section browse, with filter for region, sorting by River Name, Section Name, Class, Rating.~~
  * Uses ECAN API to show flow data for river gauges in Canterbury
  * ~~Users can comment on each Section~~
  * Section display includes links to associated events (e.g. Releases)
* Topics - summary pages for key portfolios, typically listing Issues and Resources.
  * /conservation
  * /access
  * /safety
  * /education
* ~~Issue (e.g. /article/rma-reform-vs-recreation)~~
  * Content type categorised by Topic
  * Hot issues block
* ~~Media release content type and List of issues view~~
* ~~Submission content type + view~~
* ~~Events & calendar (/events) - shows releases, races meetings, etc.~~
  * Defaults in field data from previously added event when adding new event, to ease input of multiple events.
* ~~Links (/links) - curated set of links to useful external content (to be discontinued)~~
* Executive list (/whitewaternz/executive)
  * List of Executive Officers. Currently based on XML file. ~~Now based on CiviCRM report.~~
  * Executive groups - private posting & file areas (to be discontinued)
* ~~Incident database (/safety/db)~~
  * ~~Database of fatal and near-fatal kayaking incidents, from 1963. Currently based on XML file.~~
* Gallery (/gallery)
  * Multiple galleries, images ordered by EXIF with individual weights (for when EXIF data is missing or poor)
* Membership management (/civicrm)
  * Also, some pages for joining/renewing with Paypal buttons (e.g. /civicrm/contribute/transact?reset=1&id=2)
* Blocks: 
  * Twitter
  * Facebook
  * Code of Practice
  * Accident/Incident database
  * Topics
  * River flows
* Homepage slideshow
* Search - Currently basic Drupal site search.
* Contact (/contact) - contact form to reach various Exec officers.
* Ads - Footer ad zone displaying Google Double Click for Publishers inventory.

## Other pages of note
* ~~About Whitewater NZ (/about)~~
* ~~Constitution (/constitution)~~
* ~~Annual reports (/whitewaternz#Annual_Reports)~~
* ~~Membership (/membership)~~
* ~~NZ Canoeing (/NZC)~~
* ~~Code of Practice (/article/code-of-practice)~~
* ~~Terms (/terms)~~
* ~~Privacy policy (/policy)~~

## Supporting functions
* XML sitemap for Google etc.
* Spam protection for account registrations via ~~Mollom (Mollom discontinued)~~, Spambot, Honeypot.
* ~~Global redirect (from internal paths such as node/3624 to article/perfect-storm)~~
* Analytics via Google Analytics and Mint.
* URL redirects from 627 legacy content paths
# bendavis.io - full change log

Newest first. Every change to the site gets an entry here.

## 1.7.37 - 2026-12-31
- VCV Rack page (vcv.html): meta descriptions fixed
  (Ben, 2026-12-31: "So you need to fix meta data").
  The name="description", og:description and
  twitter:description tags still described only
  QNT, VGATE and VBLK - the stale text Reddit's
  link preview pulled for today's r/vcvrack WISP
  post. All three now read: "Modules for VCV Rack
  by BenDavis.IO on Payhip: QNT (free), VGATE
  ($20), VBLK ($20), SUMO ($1), SKEY ($1), ANVIL
  ($1), DRUMFORGE ($1), and WISP, a free lo-fi
  PT2399-style delay." Metadata only - no visible
  on-page description was restored (removed on
  purpose 2026-12-12), and tiles, prices, links
  and page body are unchanged. A full-tree grep
  confirmed vcv.html was the only file carrying
  the old string.

## 1.7.36 - 2026-12-31
- VCV Rack page (vcv.html): WISP tile added as the
  eighth tile (Ben, 2026-12-31: "Make sure wisp is
  in vcv section of my site"). WISP 2.1.1 is live
  FREE on Payhip (https://payhip.com/b/h4esv, $0 /
  Free Download, no promo code); the tile links
  there and shows "WISP - FREE" like QNT's tile.
  Tile image renders/WISP-VCV.png (540x1140) is
  the shipped WISP 2.1.1 VCV faceplate composite
  (WISP-2.1.1-face.png, sha256 7cfee337...),
  formed like the existing tile images. The other
  seven tiles are unchanged.

## 1.7.35 - 2026-12-30
- Voltage Modular page (voltage.html): 35 module
  tiles added with their store panel images, so
  the page now shows 114 of the 138 live modules.
  Series One gains BRICK, CORE, DGRD, ENVCA,
  FRAME, HIHAT, HRMN, LOOP, MODV, PDST, RESEQ,
  STAL, TABL, TRSH, VOTE and WIDO; Series MINIM
  gains FLTX, REES and RIMS; Series Micro gains
  ASR, BRST, CDIV, CLMP, DICE, FLCTR, MEDN,
  OCTD, PANN, WIDN and XOVR; Series Util gains
  CMPT, SMRF, SPAN and XFAD; and a Series GTR
  section opens with CABN. Every tile links to
  its Cherry Audio store page, and the JSON-LD
  catalog and page description were updated to
  match. The remaining 24 live modules (the
  legacy line, plus GLIDV) have no usable panel
  image on their store pages or in the module
  packages, so no tiles were made for them yet.

## 1.7.34 - 2026-12-30
- VCV Rack page (vcv.html): "ALL VCV RACK MODULES
  ON PAYHIP" store link added above the back-to-home
  link (https://payhip.com/BendavisIO), and
  object-fit:contain added to the .rack tile image
  rule so a wide tile clamped by max-width:100% on a
  narrow screen keeps its aspect instead of being
  squeezed.
- Voltage Modular page (voltage.html): footer
  cross-link "BenDavis.IO on Payhip (VCV Rack)"
  (https://payhip.com/BendavisIO) added next to the
  Cherry Audio store link.

## 1.7.33 - 2026-12-22
- Links page (links.html): MINIM COMPLETE row
  removed (Ben, 2026-12-22). Its destination
  (store.cherryaudio.com/bundles/minim-complete)
  returns 404 because the bundle is hidden under
  the only-Everything-shown rule, so the row was a
  dead end for anyone arriving from the Instagram
  bio link. The other 8 rows are unchanged.

## 1.7.32 - 2026-12-15
- VCV Rack page (vcv.html): SKEY, ANVIL and DRUMFORGE
  tiles added as the fifth, sixth and seventh tiles
  (Ben's in-Rack pass and the Payhip go-live,
  2026-12-15). All three are $1 on Payhip: SKEY
  https://payhip.com/b/RbdOg, ANVIL
  https://payhip.com/b/8EbwS, DRUMFORGE
  https://payhip.com/b/rz8pC. Tile images
  renders/SKEY-VCV.png, renders/ANVIL-VCV.png and
  renders/DRUMFORGE-VCV.png (545x1140) are composites
  of each shipped plugin's own panel background and
  widget renders at their default positions, formed
  like the existing tile images. QNT, VGATE, VBLK
  and SUMO tiles unchanged.

## 1.7.31 - 2026-12-15
- Homepage (index.html): small Instagram and email icons
  added at the bottom of the main page (Ben, 2026-12-15:
  "must have instagram link on my website" / "and an email
  link" / "at bottom of main page, small icons"). Two 20px
  inline SVG icons in the site's muted grey, orange on
  hover: Instagram -> https://www.instagram.com/bendavis.io/
  and email -> mailto:support@bendavis.io. Tiles and all
  other pages unchanged.

## 1.7.30 - 2026-12-13
- VCV Rack page (vcv.html): VGATE demo link reverted
  (Ben, 2026-12-13, minutes after 1.7.29: "keep the VCV
  page exactly the same"). The VGATE tile is back to its
  pre-change form - the whole tile is once again the
  single link to Payhip - and the demo-link CSS added in
  1.7.29 is removed. The demo zip itself stays hosted in
  this repo at downloads/BenDavisIO-VGATE-DEMO-2.2.5.zip;
  the demo note moves to the Payhip product page instead.
  QNT, VBLK and SUMO tiles unchanged.

## 1.7.29 - 2026-12-13
- VCV Rack page (vcv.html): VGATE demo download added
  (Ben, 2026-12-13, after his own play-test pass on the
  demo's 15-minute expiry and his approval of the look).
  The demo zip (Windows installer, Mac .pkg, Linux
  .vcvplugin) is hosted in this Pages repo at
  downloads/BenDavisIO-VGATE-DEMO-2.2.5.zip, per Ben:
  "make sure that file goes on my GitHub pages hosting."
  The VGATE tile keeps its exact size and its image +
  name buy link to Payhip; one small link in the page's
  own link style sits under the name: DOWNLOAD DEMO
  - 15 MIN. QNT, VBLK and SUMO tiles unchanged.

## 1.7.28 - 2026-12-12
- VCV Rack page (vcv.html): SUMO tile added as the
  fourth tile (Ben approved in chat, 2026-12-12).
  SUMO went live on Payhip the same day
  (https://payhip.com/b/di0C1, $1); the tile links
  there and shows the price the same way the other
  tiles do ("SUMO - $1"). Tile image
  renders/SUMO-VCV.png (546x1140) is the tight face
  crop of the SUMO straight-on front render, formed
  like the other three tile images. QNT, VGATE and
  VBLK tiles unchanged; no description text
  restored; homepage untouched.

## 1.7.27 - 2026-12-12
- VCV Rack page (vcv.html): hero 3D render removed
  (Ben, 2026-12-12: "Take 3d render image off of
  subpage - that should just live on homepage").
  The skiff shot (renders/VCVRACK.png in the
  .shot div under the VCV RACK heading) is gone
  from vcv.html. Module tiles (own images, names,
  prices, Payhip links) and the back link
  unchanged. The homepage is untouched - the same
  render stays as its VCV RACK tile image.

## 1.7.26 - 2026-12-12
- VCV Rack page (vcv.html): description text
  removed (Ben, 2026-12-12: "take away description
  text on vcv page"). The feat blurb under the
  skiff shot ("Modules for VCV Rack. QNT is the
  scale source, VGATE is the 8-channel pattern
  sequencer that shares that scale, and VBLK is
  the recordable fader bank.") is gone. Heading,
  skiff shot, module tiles (names, prices, Payhip
  links, renders) and the back link unchanged.

## 1.7.25 - 2026-12-11
- VCV Rack page moved off datum.html (Ben,
  2026-12-11: "Not datum.html, all vcv will live on
  this page"). The VCV Rack catalog now lives at
  bendavis.io/vcv.html - every VCV module goes
  there. datum.html is now only a redirect stub to
  vcv.html so old links land on the VCV page
  instead of a 404; no VCV content lives at
  datum.html. Homepage VCV RACK tile and the
  /links VCV RACK row now point at vcv.html.
  Page content unchanged (incl. the 1.7.24 QNT
  gap fix); canonical + og:url repointed.

## 1.7.24 - 2026-12-11
- VCV Rack page: QNT white-gap fix (Ben, 2026-12-11
  screenshot: pale bar to the right of the QNT
  faceplate). The QNT image itself has no gap
  (360x1140, content to the edge) - the bar was the
  tile wrapper's pale background (#e8e6e1) showing
  where the caption widened the tile past the narrow
  QNT image. Scoped to the rack row on datum.html:
  rack tiles are now centered flex columns so the
  wrapper sizes to the image, and the rack wrapper
  background is transparent. Voltage Modular grid
  pages unchanged.

## 1.7.23 - 2026-12-11
- VCV Rack page fix (Ben, 2026-12-11: page doesn't
  show VBLK, and QNT's scale is huge; also don't
  mention Datum as a selling point - they're just
  VCV modules).
  - VBLK added (/datum.html): tile VBLK - $20 to its
    Payhip page (https://payhip.com/b/hcAg9), image
    renders/VBLK-VCV.png (the module's real Rack face
    proof, 1260x1140). Links (/links.html): VCV RACK
    row subtitle names VBLK, new VBLK row added.
  - QNT scale fixed: the page no longer uses the
    equal-width .grid for modules. New .rack flex row
    shows every module at the same height (340px,
    260px on mobile) with width auto, matching the
    previews' shared real height (1140px) - QNT is
    narrow, VBLK mid, VGATE wide, as in a real rack.
  - Datum wording removed from the VCV page: meta /
    og / twitter descriptions, hero alt and the
    feature line now read "Modules for VCV Rack"
    naming QNT, VGATE and VBLK. Filename datum.html
    unchanged.

## 1.7.22 - 2026-12-10
- Label change (Ben, 2026-12-10: website says
  "datum-vcvrack" - take datum out): the VCV Rack
  label no longer carries Datum.
  - Homepage (/index.html): tile now reads VCV RACK
    (was DATUM - VCV RACK); tile image alt now
    "VCV Rack". Tile still links to datum.html.
  - VCV page (/datum.html): page title, og:title,
    twitter:title and the H1 now read VCV Rack /
    VCV RACK (Datum removed). Body copy describing
    the Datum modules themselves is unchanged, and
    the filename datum.html is unchanged.
  - Links (/links.html): top row title now VCV RACK
    (was DATUM FOR VCV RACK); subtitle unchanged.

## 1.7.21 - 2026-12-08
- NEW PAGE (/datum.html): DATUM - VCV RACK. The Datum
  modules for VCV Rack now have their own section on
  the site (Ben, 2026-12-08: "make Datum section on
  my website"). Hero is the existing desktop skiff
  render (renders/VCVRACK.png); the page carries two
  individual module tiles only, per the standing
  site rule (individual modules only, no bundle or
  storefront links): QNT - FREE
  (https://payhip.com/b/pXTPi) and VGATE - $20
  (https://payhip.com/b/BLRd3), with the modules' own
  Rack previews as the tile images
  (renders/QNT-VCV.png, renders/VGATE-VCV.png).
- Homepage (/index.html): the VCV RACK tile now links
  to datum.html instead of straight to the Payhip
  store, and is labelled DATUM - VCV RACK. Tile image
  unchanged.
- Links (/links.html): two rows added at the top of
  the link list - DATUM FOR VCV RACK (to
  https://bendavis.io/datum.html) and VGATE - VCV
  RACK (to the VGATE Payhip product page). All
  existing rows unchanged.

## 1.7.20 - 2026-12-07
- Homepage (/index.html): the VCV RACK tile image's
  background reworked - the near-white backdrop is
  gone. The desktop skiff render (the audited
  production-parts render itself, unchanged) now sits
  on a dark studio backdrop in the VOLTAGE MODULAR
  tile's family above it: page-matching #0b0d0f base
  with a broad, soft pool of light behind the case so
  the black skiff and panels stand out by silhouette.
  Ben (2026-12-07): "the white background doesn't
  work with the rest of the page. Maybe a background
  like the VM skiff above it but with softer lighting
  to make the black panel stand out." Tile link and
  markup unchanged; no other tile or page changed.

## 1.7.19 - 2026-12-07
- Homepage (/index.html): the VCV RACK tile image is
  now the final icon - the 3D desktop skiff render
  (black pod case holding just QNT + VGATE, built from
  the modules' production Blender parts), replacing the
  interim Rack-screenshot composite from 1.7.18. The
  tile still links straight to the Payhip store
  (https://payhip.com/BendavisIO); no other tile or
  page changed. Ben (2026-12-07): "Put it on the site
  and I'll see if it fits the look."

## 1.7.18 - 2026-12-07
- Homepage (/index.html): VCV RACK entry added to the
  home grid, linking straight to the Payhip store
  (https://payhip.com/BendavisIO) - no intermediate
  page. QNT and VGATE are the first BenDavis.IO modules
  for VCV Rack, sold per module on Payhip (Ben, voice
  2026-12-07). The tile image is an interim composite
  of Rack's own module screenshots of the two shipped
  2.2.5 faces (Rack -t previews); Ben's chosen final
  icon - a 3D tabletop skiff render holding just the
  two modules - replaces it when that render lands.
  When the per-module Payhip product pages exist, the
  store-root link is the swap point (record:
  goals/bendavis-io-website/hidden_files/
  vcv-homepage-entry-2026-12-07.md). No other tile or
  page changed.

## 1.7.17 - 2026-12-04
- Voltage Modular catalog (/voltage.html): BEST SELLERS
  section added above SERIES ONE, surfacing the eight
  modules with verified paid sales across Nov 6-Dec 4
  (RIME, ANVIL, PHSE, BIAMP, GANG, SPRD, ORRERY, WISP -
  sales records in ~/workspace/vm/SALES-TREND-2026-12-04.md).
  Tiles are verbatim copies of the existing series tiles;
  no links or prices changed. Marketing merchandising under
  Ben's delegated site authority (2026-11-09).

## 1.7.16 - 2026-12-03
- Voltage Modular catalog (/voltage.html): tile added
  for VIEW, live in the store (dashboard Build 6,
  product 9794, published 2026-12-03). Ben ruled
  (2026-12-03) that VIEW is Series One - its panel
  prints SERIES ONE and it stays Series One - so the
  tile stands in SERIES ONE at its alphabetical
  position (after VIBE, before WALL), per the standing
  alphabetical-within-section rule. The JSON-LD
  ItemList entry was added at the matching position
  (49) and positions were renumbered to match the
  displayed order. Tile render is VIEW's own
  seated-screw skiff render. No other tile or page
  changed.

## 1.7.15 - 2026-12-03
- Voltage Modular catalog (/voltage.html): BOIL tile
  moved back from SERIES MINIM to SERIES ONE, on
  Ben's correction (2026-12-03) - BOIL is a Series One
  module; the 1.7.12 move to MINIM rested on the copy
  of record's series line, which Ben overrules. The
  tile stands in SERIES ONE at its alphabetical
  position (after BIAMP, before BONG), per the
  standing alphabetical-within-section rule; the
  JSON-LD ItemList entry moved with it (position 5)
  and positions were renumbered to match the displayed
  order. Tile markup, link and render unchanged. No
  other tile or page changed.

## 1.7.14 - 2026-12-03
- Voltage Modular catalog (/voltage.html): STANDING
  SITE RULE, on Ben's ruling (voice, 2026-12-03) -
  within every series section, the module tiles are
  sorted alphabetically by the module's displayed
  name. All six sections re-sorted in this pass
  (SERIES ONE, SERIES TEMPER, SERIES MINIM, SERIES
  MICRO, SERIES CIRCUIT, SERIES UTIL); the JSON-LD
  ItemList positions were updated to match the new
  displayed order. Section order is unchanged, and
  the site's top-level order (Voltage Modular, Tern,
  First Contact) is untouched - the rule applies
  underneath the Voltage Modular page only. No tile
  markup, link or render changed - order only. Every
  future tile added to the page goes in at its
  alphabetical position in its section.

## 1.7.13 - 2026-12-03
- Voltage Modular catalog (/voltage.html): new SERIES
  CIRCUIT section added on Ben's ruling, with tiles for
  the two live Series Circuit modules - SKEY and SUMO.
  Both are live in the store (SKEY dashboard Build 10,
  SUMO dashboard Build 10) and their series of record is
  Series Circuit; the page had no Circuit section, so
  they had no tiles until now. SUMO's tile links its
  store page under its server slug (modules/sumr, the
  name it shipped under before the SUMO rename). Renders:
  renders/<CODE>.png with renders/thumbs/<CODE>.jpg,
  from each module's own store skiff render (the v4
  seated-screw set now on their dashboard builds). PUNK
  is also Series Circuit per the same ruling but is not
  live yet, so it has no tile. No other tile or page
  changed.

## 1.7.12 - 2026-12-03
- Voltage Modular catalog (/voltage.html): BOIL tile
  moved from SERIES ONE to SERIES MINIM - BOIL went
  live in the store today (dashboard Build 4) and is
  a Series MINIM module per its copy of record (it is
  also a MINIM Complete bundle member); its tile had
  been placed in Series One. BIAMP (dashboard Build 2)
  and BALV (dashboard Build 7) also went live today -
  their tiles already stand in SERIES ONE and SERIES
  UTIL and are unchanged. No other tile or page
  changed.

## 1.7.11 - 2026-12-03
- Voltage Modular catalog (/voltage.html): new SERIES
  MICRO section added on Ben's ruling, with tiles for
  the six live Series Micro modules - SPRD, GRAB, TONE,
  RAMP, PROD and QUAD. Renders: renders/<CODE>.png with
  renders/thumbs/<CODE>.jpg, from each module's own store
  skiff render (SPRD from the canvas-fix v3 skiff now on
  its dashboard build). No other tile or page changed.

## 1.7.10 - 2026-12-03
- Voltage Modular catalog (/voltage.html): tiles added for
  two modules Cherry Audio approved and that were put live
  in the store today - MDLO and GATRV in SERIES ONE.
  Renders: renders/<CODE>.png with renders/thumbs/<CODE>.jpg,
  from each module's own store skiff render. GRAB, TONE,
  RAMP, PROD and QUAD also went live today but have no tile
  yet: all five are Series Micro, which has no section on
  the page - their placement awaits Ben's word (same
  treatment as SPRD in 1.7.9). No other tile or page
  changed.

## 1.7.9 - 2026-12-03
- Voltage Modular catalog (/voltage.html): tiles added for
  four modules Cherry Audio approved and that were put live
  in the store today - ORRERY in SERIES ONE, RIME in
  SERIES TEMPER, INVRT and GANG in SERIES UTIL. Renders:
  renders/<CODE>.png with renders/thumbs/<CODE>.jpg, from
  each module's own store skiff render. SPRD also went live
  today but has no tile yet: SPRD is Series Micro, which has
  no section on the page - its placement awaits Ben's word
  (same treatment as VIEW, SKEY and SUMO in 1.7.8). PHSE
  Build 6 also went live today, updating the already-live
  PHSE; its tile already existed. No other tile or page
  changed.

## 1.7.8 - 2026-12-03
- Voltage Modular catalog (/voltage.html): tiles added for
  eight modules Cherry Audio approved and that were put live
  in the store today - AURA, FAR, GRNLR, TIMP and WISP in
  SERIES ONE (AURA and GRNLR are Series One FX; FX tiles sit
  in the Series One grid), SINA in SERIES MINIM, CVWRP and
  TRIM in SERIES UTIL. Renders: renders/<CODE>.png with
  renders/thumbs/<CODE>.jpg, from each module's own store
  skiff render. VIEW, SKEY and SUMO also went live today but
  have no tile yet: VIEW has no series of record, and SKEY /
  SUMO are Series Circuit, which has had no section on the
  page since the 2026-11-28 BIAMP ruling - their placement
  awaits Ben's word. No other tile or page changed.

## 1.7.7 - 2026-11-28
- Voltage Modular catalog (/voltage.html): BIAMP tile moved
  from the SERIES CIRCUIT section into SERIES ONE, per Ben's
  ruling the same day - BIAMP re-homes to Series One (Series
  Circuit has the PCB look; BIAMP's face reads Series One).
  The SERIES CIRCUIT section held only BIAMP, so its header
  is removed. No other tile or page changed.

## 1.7.6 - 2026-11-28
- Voltage Modular catalog (/voltage.html): BIAMP tile added
  under a new SERIES CIRCUIT section - BIAMP (split-band
  distortion, Cherry Audio product 9862) was submitted to the
  store today (submission 8915); its tile joins the catalog in
  the same pass, linking to its Cherry Audio store page.
  Render: renders/BIAMP.png with renders/thumbs/BIAMP.jpg,
  from the module's own store skiff render. No other tile or
  page changed.

## 1.7.5 - 2026-11-10
- /links: the First Contact "in development" teaser row is
  REMOVED, per Ben's ruling (2026-11-10). It was the only
  non-link row on a link page; it returns when a First
  Contact product page exists for it to point at. The six
  link rows are unchanged.

## 1.7.4 - 2026-11-10
- NEW PAGE /links - a link-in-bio page in the site's own
  style: WALL (newest module), the Everything Bundle, the
  Voltage Modular catalog, MINIM Complete, the Tern free
  public beta, and the Cherry Audio store, plus the First
  Contact "in development" teaser. Built as the destination
  for the @bendavis.io Instagram profile link; the profile
  link switches from the bare homepage to /links with this
  release. Approved by Ben, 2026-11-10.

## 1.7.3 - 2026-11-07
- Tern page (/tern.html): the OS logos on the three download
  buttons are now the real marks - the Windows perspective
  logo, the Apple silhouette, and Tux for Linux - replacing
  the hand-drawn approximations (the Linux icon was a face
  in a circle; the Apple was a rough knock-off). Per Ben's
  direction, 2026-11-07.

## 1.7.2 - 2026-11-07
- CODER manual (/coder/manual.pdf) revised per Ben's ruling:
  the language reference is now complete. All 38 words of the
  CODER language have full entries (argument ranges and exact
  behaviour), plus the gate() rule, pattern reading rules,
  feedback rules, and the full list of edit-time checks -
  extracted from the build-10 implementation, not the old
  manual. Two corrections: the error readout is the status
  line at the top of the panel (not under the PLAY box), and
  quantize tie-breaking is stated per mode. 7 pages -> 14.
  Manual source: ~/workspace/vm/coder-rescue/manual.md;
  gap report: ~/workspace/coder-manual/GAP-REPORT.md.
  Published to the live site 2026-11-07 on Ben's GO.

## 1.7.1 - 2026-11-07
- /test REMOVED from the public site. With the site live at
  the root, /test was a second public copy of every page.
  Changes are now built on a staging branch and previewed
  privately before publishing; the front page changes only
  on Ben's GO. The pages themselves are unchanged at the
  root, and the /test files stay in the repo history.

## 1.7.0 - 2026-11-07
- THE SITE IS LIVE: the /test site is promoted to the front
  page of bendavis.io, per Ben's ruling (2026-11-07 09:27 -
  the promotion waited only on the finished case render,
  approved 2026-11-07 10:29). The root now serves the full
  site: home, the Voltage Modular catalog, and the Tern page.
  The coming-soon page is retired; headline.png and soon.png
  stay in the repo as its record. /test stays up, unchanged
  apart from the case tile below.
- Home: the Voltage Modular tile image is now CASE2 - the
  two-tier case holding the top ten modules (top row KICK,
  BOOL, RECT, QDIV, BELL at ~45 degrees; bottom row BONG,
  FOLD, ORBIT, PLATE, TIC at ~20 degrees), composited from
  the modules' own flat front panels - no generated pixels.
  Case design by Argon (HIGH consult), adjudicated against
  the real masters and built by Muse; approved by Ben.
  On-page image renders/CASE2.png; the full 2400x1800 master
  is renders/CASE2-2400.png. This closes the 1.5.1 interim:
  the CASE.png attempt (1.5.0) and the SKIFF.png skiff stay
  in the repo as the documented earlier attempts.

## 1.6.2 - 2026-11-06
- /test Tern page: the macOS build is out - the greyed COMING SOON
  tile is now a live download button for Tern-0.3.0-beta.1.dmg
  (universal VST3 + standalone). Beta line updated: all three
  platforms available; the Mac build runs to about November 20,
  2026, a day past the Windows/Linux builds.

## 1.6.1 - 2026-11-06
- REVERT of 1.6.0 at Ben's direction: the landing page is back to
  the plain coming-soon page. The support@ + header-logo change
  belongs on the Cherry Audio store page, not bendavis.io.

## 1.6.0 - 2026-11-06
- Landing page rebuilt in the test site's Style C treatment: the
  headline logo now sits as a page header (same logo and header
  styling as /test), COMING SOON below it.
- Public support contact added: support@bendavis.io (mailto),
  shown on the landing page.

## 1.5.1 - 2026-11-06
- /test home: INTERIM REVERT - the Voltage Modular tile image
  is back to the flat 19-module skiff (renders/SKIFF.png).
  The two-row virtual case (renders/CASE.png, shipped in
  1.5.0) failed Ben's review as a warped composite and is
  SUPERSEDED, pending an Argon-designed case rebuild.
  CASE.png stays in the repo and on disk as the documented
  failed attempt; it is not deleted.

## 1.5.0 - 2026-11-06
- /test home: the Voltage Modular tile image is now a two-row
  virtual case (renders/CASE.png): the top 10 modules, 5 + 5 -
  top row KICK, BOOL, RECT, QDIV, BELL tilted back ~45 degrees;
  bottom row BONG, FOLD, ORBIT, PLATE, TIC at ~10 degrees -
  with blank panels padding each row. Membership and order are
  Ben's pick, revisited as sales data lands. The full
  19-module skiff (renders/SKIFF.png) is unchanged and remains
  the complete-catalog image wherever it is referenced,
  including its regenerate-on-approval rule.

## 1.4.0 - 2026-11-06
- /test Tern page copy rewritten as product copy: the bullets
  now describe Tern as the instrument it is (a step sequencer,
  sampler and FX instrument in one grid) instead of reading
  like a beta test report. The beta facts sit in one
  small-print line: public beta 0.3.0, Windows and Linux
  available now, macOS in development, this beta build runs
  until about November 19, 2026.
- /test home: the Voltage Modular tile image is now a full
  skiff render (renders/SKIFF.png) - every approved module
  loaded side by side in gallery order, blank panels filling
  the last row. STANDING RULE: the skiff is regenerated every
  time Cherry Audio approves a module; the new module's
  render joins the skiff at approval.

## 1.3.1 - 2026-11-06
- CODER landing page removed (Ben's call - "only link to the
  manual"): the manual's home is the direct link,
  /coder/manual.pdf. The /coder/ page is gone; the PDF and
  the front page are unchanged.

## 1.3.0 - 2026-11-06
- CODER manual published on the site: the complete manual for
  the CODER live-coding module now lives at /coder/manual.pdf,
  with a small landing page at /coder/ (the store page cannot
  host documents, so the manual's home is here). Front page
  unchanged.

## 1.2.1 - 2026-11-05
- Test page REBUILT to Ben's corrected brief: a professional
  company page from the 90s, not a personal blog. Masthead with
  the panel-font wordmark and a ruled navigation bar, company
  voice throughout (products, catalog-style module listing,
  company background), copyright footer. The personal-blog
  material and jokes are out. Style v4: Arial, lighter body
  text. The live style backend is unchanged.

## 1.2.0 - 2026-11-05
- The /test page is now DYNAMIC (Ben's architecture: static
  frontend, dynamic backend). The page itself is static HTML on
  GitHub Pages, but it polls a live style state (held in repo
  issue #1, of all places) every 3 seconds and re-renders -
  colors, font, layout, headline treatment - so the style can be
  steered live with hotter/colder feedback while Ben watches.
  When a style wins, it gets baked into the static pages.

## 1.1.6 - 2026-11-05
- COMING SOON re-rendered per Ben's exact spec: the SAME
  letterforms and size as the original red render (kit font,
  filled geometry) - now white and hollow, the letterforms'
  silhouette outline only, no cell grid.

## 1.1.5 - 2026-11-05
- COMING SOON: the Argon contour lettering is out (Ben's call -
  "original was better"). Restored the panel kit-font white
  outline render from 1.1.2.

## 1.1.4 - 2026-11-05
- COMING SOON outline redesigned by Argon per Ben; white outline
  only. The hollow-square render is replaced by Argon's engraved
  double-rule lettering: a 1 px pure-white outer contour with a
  1 px steel-gray inner calibration rule, hollow throughout,
  392x64 (cap height exactly two-thirds of the logo's).

## 1.1.3 - 2026-11-05
- Front page vertical centering made real (full-height page +
  middle-aligned cell); the logo and COMING SOON now sit at the
  true center of the window, both ways.

## 1.1.2 - 2026-11-05
- COMING SOON re-rendered per Ben: no red - the letters are now
  hollow outlines in white (panel-font glyphs drawn as outlines).

## 1.1.1 - 2026-11-05
- Coming-soon page stripped to the essentials per Ben: logo and
  COMING SOON only, centered both ways. Store link, explanatory
  text and the test-site pointer removed from the front page
  (the test site itself is unchanged at /test).

## 1.1.0 - 2026-11-05
- Main page is now a "coming soon" placeholder: black page, the
  name and COMING SOON set in the Voltage Modular panel bitmap
  font (the 3x5 glyph set from the module design kit, rendered
  to PNG), a store link, and a pointer to the test site.
- The full site (frameset + all four pages) moved to /test for
  testing while the real front page is designed.

## 1.0.0 - 2026-11-05
- Site launch. Hand-written HTML 4.01 frameset: left navigation
  frame + content frame, black background, Times New Roman,
  no CSS, no scripts, no tracking.
- Pages: Home/Blog (main.html), Modules (modules.html),
  Music (music.html), About (about.html).
- Modules page lists the live Series One catalog and bundles;
  Music page lists Cycles (2019), Mures EP (2024), Verified
  (2025), Verified (DJ Manny Remix) (2026).
- Hosted on GitHub Pages (repo: bendedavis/bendedavis.github.io)
  with the custom domain bendavis.io (Namecheap DNS, HTTPS via
  GitHub's certificate).

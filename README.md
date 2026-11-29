# Photo Safari

A tutorial game about wildlife photography, in one file. Open
`index.html` in any browser — no server, no build, no dependencies, no
network — or play it as served from `main` at
https://dermot-r-cochran.github.io/photo-safari-tutorial-game/ , which is
the same file and nothing else. Progress saves to that browser's
localStorage only, per drive, and so do the past days: when you start
the next day on a drive, that day's scorecard and its stops' lines are
kept under the date beneath the contact sheet, and the transcript is
cleared. A page reopened mid-drive, or a drive you come back to, picks
up where your last action left it — the stop just opened, the verdict
just read, the endcard once the day is done — rather than at the top of
the day's transcript. *`tools/check-play.js`, which plays the page on a
stub for the browser: a page reopened on the same store comes back to
the same drive with its frames and its card and lands on the stop just
opened, or on the endcard of a finished day, holds that landing while a
photograph above it loads, keeps it when the browser would put the view
back where it was before a reload, and lets it go once you scroll; and
the next
day puts the card under the date, clears the transcript, and proposes
yesterday's pair of cameras.*

## What it is

You are in a vehicle on the Mara at first light with a crop-sensor DSLR
and an 18–400 mm zoom, and something is standing on a termite mound
against the sun. The game puts to you the choices a photographer makes
in the field — what to expose for, which mode, how tight, whether to
wait for the cloud, whether to let the boatman throw the fish — and then
develops the frame you would have got: sharp or blurred, clean or noisy,
a keeper or one for the folder, and, if a keeper, which competitions it
can enter.

The frame is a verdict in words, the way a contact sheet is a set of
decisions, and every verdict names the lesson behind it. Every step is a
real choice — two to four settings or framings, each with a cost, and every stop asks two or three questions; the second may depend on how you answered the first — and
when a frame is one for the folder — kept, not shown — you try the stop
again until it gives you a keeper, because you cannot drive on from a
frame for the folder; you can abandon the stop instead. The contact
sheet keeps the last frame you pressed and keeps a plain count of the
drive: stops played, keepers, keepers first time, stops abandoned, and
under each stop how many presses it took. After the
verdict, at twenty-seven of the stops, the page shows the frame the stop was
learned on — the author's own photograph from that outing — as a
comparison, never as the answer: your choices may have got you a better
frame, or a worse one, and the words say which. At eight stops so far
the author's own frame of the same scenario got wrong is there too:
the frame your settings made comes first and large, the other sits
small beneath it, and the captions say what changed. A frame the
author's site took down as below its bar is only ever the one got
wrong, never the one learned on. *`tools/check-play.js` plays each of
these on every drive: a frame for the folder offers try again and
abandon and nothing else, an abandoned stop reads so on the sheet and
the drive moves on, the frame the stop was learned on comes after the
verdict with the frame your settings made first and large, a stop shot
twice shows its second frame, and the sheet's counts are the card's.*

This is written by a novice for other novices and for younger
photographers. Nothing in it is expert opinion. Every lesson was
learned by getting it wrong first, and the photographs are the evidence.

**The cameras are the author's own**, and the numbers are their numbers:
a crop-sensor DSLR, 14 megapixels, that carries an 18–400 mm autofocus
zoom, a 50 mm autofocus prime or a 70 mm macro, and a crop-sensor
mirrorless with a 150–500 mm auto-tracking zoom. **Before each drive or
walk you choose the main camera and the companion**, one lens on each
body, and there is no changing lenses in the field; at each stop you
choose which camera is in your hands — a choice beside the questions,
counted against none of them — and the lens on it gives what it can of
the focal length you reach for. A 50 mm at a topi sixty metres
off is a dot; a 150–500 will not go wide for the whole dawn; a zoom
focuses no closer than about 1:4, so the woodland floor at 1:1 wants the
macro on one of the bodies. The lessons were learned on the DSLR's
thresholds — where its ISO gets noisy, where its pixels diffract, that
it has a mirror and no lock-up for it — and they may not carry to yours.
The mirrorless has no mirror to thump and is cleaner at high ISO by an
amount no field note has measured yet, so it is scored on the DSLR's
noise thresholds until one does. A newer body may call the vivid setting
a picture style or a film simulation. The decisions generalise; the
thresholds are the ones to check against your own camera's manual and
your own frames.

Five drives:

- **The safari drive** — fifteen stops on the Mara, at Nairobi and at
  Amboseli, first light to dusk. A topi against the sunrise, a young lion at the wrong aperture, an ostrich
  the lens could not find, a young lion on a vehicle track, a roller in
  eight colours, vultures at a kill, a hyena nobody can find, elephants
  under Kilimanjaro at noon, flamingos under the cloud that made the
  picture, a jacana the colour of the grass, a courting pair, a lion in
  the last of the light. *`tools/check.js`, checks "every stop is on
  exactly one route of its own" and "the route as shipped must be
  playable"; `tools/check-docs.js` holds the count.*
- **Off the drive** — a boat on Lake Naivasha and the Giraffe Centre,
  on the road between the parks, one afternoon: a fish eagle and a
  boatman with a bucket, a pelican that swam up for the same bucket, a
  giraffe at a rail. Three encounters arranged before you got there,
  kept off the game drive because they are not part of one.
  *`tools/check.js`, the same two checks; `tools/check-docs.js` holds the
  count.*
- **Home ground** — a deer park in mist, a pond, a beech wood, two
  islands, a reservoir hedge, a hill and a tidal island's flats near
  home, the week after, on foot: a herd at the fifty metres the park
  asks for, the moon by day over the same park, a duck that surfaces
  where you were not pointing, the one
  mode the safari never needed, a ringed gull, a chick on the boulders
  with its parent watching, a sloe that looked like macro and measured
  at one to seven, a goat that nobody owns, a crow on the causeway rocks
  with the dial still set for the flock. *`tools/check.js`, the same two
  checks.*
- **Two cities** — a museum yard in Nairobi and a café table in Malmö:
  a hyrax that chose a coffee machine, a pigeon with the manners of a
  regular. The animals that live where people do, and the one category
  that is for them; the buildings themselves stay out. *`tools/check.js`,
  the same two checks, and the check "the two city stops file as Urban
  Wildlife": every path at both stops, on every kit, files there, and a
  keeper has the world awards open and the federation's sections shut.*
- **Today's drive** — six stops picked from the safari day by the date,
  in the order of the day. The same day gives everyone the same drive;
  tomorrow is different. A day played here needs no next-day button to
  be kept: once the date has moved on, its card is in the past days
  under the drive's own date, and the pair of cameras it was played on
  is the pair proposed. Its About button reads *Today's drive again*,
  not *Next day on this drive*, since the stops stay the date's until
  the date moves on. *`tools/check.js`, the route checks whose failures
  read "today's drive is not deterministic" and "today's drive is not in
  the order of the day"; that tomorrow differs is only a warning there.
  `tools/check-play.js`, on a clock it can move: a day played and the
  page reopened on the next date finds the card in the past days under
  the drive's own date, its pair proposed and its save cleared, once and
  not twice; a day with no shutter pressed leaves no card; and a page
  left open over the change of date goes on saving the day it has on
  screen; and on every drive the button and its question carry that
  drive's words.*

## What it teaches

The lessons are the author's own field notes and site rules, written
into the game as they were learned:

- **The three modes.** *M for macro, A for walking around, S for
  shooting birds* — the DSLR's dial habit, and that of bodies like it;
  the mirrorless is not claimed to follow it — and why: aperture priority lengthens the shutter
  once Auto ISO hits its cap, which is fine for a lion and fatal for a
  mushroom in a breeze; shutter priority is the only mode that promises
  1/2000 s to a landing vulture; manual leaves a frame dark rather than
  blurred, and a dark raw file is recoverable. *`tools/check.js`, the
  check "the model's numbers are the README's": at first light, A reaches
  its ISO cap and lets the shutter run out, S and M stop at the cap and
  leave the frame dark, and manual holds the shutter it was given; the
  same file develops every path at every stop on every kit within the
  dials (check "every path on every kit develops cleanly and keeps its
  invariants").*
- **Exposure, sharpness, depth and noise**, from a small model of a real
  camera: a 14-megapixel crop sensor with 5-micron pixels, so
  diffraction softens from f/11 and is plain by f/16; ISO 400 clean, 800
  fine, 1600 showing chroma noise that a vivid picture control amplifies;
  depth of field about a millimetre at 1:1 and f/8; mirror slap between
  1/15 s and 1/2 s on a support unless live view keeps the mirror up.
  *`tools/check.js`, the check "the model's numbers are the README's"
  holds each of these on a made-up stop: the three motion floors, the
  hand-held rule and the stabiliser's two stops, the noise steps at 400,
  800, 1600 and 3200, f/16 and the doubling at 1:1, the millimetre at
  f/8, and the mirror's band with live view as the way out. The path
  check holds every number the model gives to a number, and every
  finding to a lesson in `LESSONS`.* The two words the lessons lean on,
  a stop (of the drive, and of light) and EV, are explained under
  *Words used here*, folded on the About card. *`tools/check.js`, the
  check whose failures begin "the About card has no folded Words used
  here" and "the words fold": the fold is there, says what a stop of
  light is, and gives EV at the ISO the page states it at.*
- **The vivid dial.** The house look for scenery, and the wrong setting
  for a white bird in hard light or a subject that is already saturated.
  *`tools/check.js`, the same model check: vivid sinks a white subject
  and a saturated one, standard holds the whites, and standard on
  scenery reads flat in kind light only.*
- **What is in the frame besides the subject.** A vehicle track, a
  balloon, a feeding rail, three people on a far vehicle, a numbered leg
  ring — and what each does to the frame's category and to its
  competition eligibility, which are different questions.
  *`tools/check.js` holds every category to the six the game files under
  and every tag to a rulebook, and the check "what each presence does to
  the frame's category and its tags" holds each of these on a made-up
  stop: a track leaves the subject Wildlife and shuts the federation's
  sections, and framed out opens them again; a rail or a balloon makes
  the frame Documentary; the watchers on a far vehicle do the same in a
  loose frame and not in a tight one, and so do distant figures with no
  vehicle; a built place shuts the federation's sections with no tell to
  name; a ring is noted as allowed.*
- **The rulebooks**, which disagree with each other on purpose. The
  game tags every keeper with the competitions it could enter, by the
  short names the author's portfolio uses: **DCC**, Dublin Camera Club's
  open competition (any subject, wholly your own work); **WNPA**, the
  World Nature Photography Awards (no captive animals, no baiting, but
  built environments and feral animals allowed); and **IPF-Nature** and
  **IPF-Wildlife**, the Irish Photographic Federation's nature and
  wildlife sections under the FIAP definitions (no human element at all,
  except a scientific ring; no feral animals; wild and free for the
  wildlife section). Each tag expands to its full name on the page, and
  each rulebook card links to the rules themselves — the cards are one
  reader's summary written for a game, not the rules. A frame that is
  not a keeper carries no tags: it is entered nowhere, so what the
  rulebooks would have said of it is beside the point. *`tools/check.js`,
  check "only a keeper is tagged: a frame for the folder is entered
  nowhere" (which also fails a keeper without DCC), the failure
  "IPF-Wildlife without IPF-Nature", and the rulebook check that every
  card has an https link to the rules.*
- **Ethics that the picture cannot show.** A baited eagle, a captive
  giraffe, a mating pair, a driver asked to leave the track, a
  recognisable stranger, a chick put off its boulder, a background
  softened afterwards — and the note each frame must carry, or the
  folder it must stay in, or the one competition it can still enter.
  *`tools/check.js`, check "a frame that is not a keeper always says why"
  (a finding that sinks or bars it), and the presences check above holds
  each case the frame carries as a flag: baited, captive, softened
  afterwards and disturbed each stay a keeper in the open competition
  only, and a recognisable stranger or a mating pair bars the frame with
  no tags at all. The driver asked to leave the track is a lesson, not a
  flag, and has no test of its own.*
- **The lens is the decision.** What is on each body was settled at the
  bag, and the stop gets what that lens can give: the reach it has, the
  width it has, how close it focuses. The companion is there for the
  stop the main camera cannot make. *`tools/check.js`, checks "the kit:
  every kit a body and a lens; every route's pair two kits on different
  bodies" and "the route as shipped must be playable: one of its two
  default kits yields a keeper at every stop on it"; and the model check
  holds the reach, the wide end and the close focus of each lens: 500 mm
  on the 18–400 stops at 400, 18 mm on the 150–500 starts at 150, and
  1:1 on anything but the macro is about 1:4.*
- **The note.** Never describe what is visible; add what is not. Except
  when the subject genuinely fails to read, and then the note may say
  where to look. *No test yet: a rule of the writing.*

## How it is built

The whole game is `index.html`. Everything the player can meet lives in
the data structures at the top of its script — `CAMERA`, `BODIES`,
`KITS`, `PRESETS`, `ENCOUNTERS`, `EXAMINE`, `RULEBOOKS`, `LESSONS`,
`ROUTES` — and the engine below them never needs editing to add a stop. A stop is a scene
(the light as an exposure value, the subject's motion, distance and
depth, what else is in the frame), two or three decisions with two to
four options each, a note and an afterword. An option may name a settings
preset, set individual fields, and override the subject, light or frame,
and an option in the first decision may carry `then`, a second question
of its own asked in place of the stop's, so the second question can vary
with the answer to the first. The
engine assembles the choices, resolves the exposure the camera would
actually make, and raises findings — each one a key into `LESSONS`.

`tools/check.js` runs the model without a browser: every stop under
every path through its questions on every kit, every finding a real
lesson, every tag a real rulebook, every route's default pair on two
bodies and able to make a keeper at each of its stops, every drive
resolving, today's drive deterministic. It
is what CI runs, and it installs nothing.

`tools/check-play.js` plays the page without a browser. It runs the same
script with a stub for the document: every element the HTML gives an id,
elements that keep what is written to them, a localStorage in memory, a
`confirm` the check answers and a clock it can move on by a day. Then it
does what a player does, on every
drive: sets out with a pair of cameras, looks at something, picks up the
companion, answers the questions, presses the shutter, reads the verdict
and the frame beneath it, tries a stop again, abandons one, drives on to
the endcard, reopens the page on its save and finds it where it was
left, starts the next day, and comes back to today's drive on the next
date. Which
paths are keepers it reads from the model, so a stop that changes is
still played right. The page gets no test hook; the stub only stands in
for the browser.

Each capability in the lists above names the check in `tools/check.js` or
`tools/check-play.js` that proves it, by the comment it sits under or the
failure it prints, or says it has no test yet (the README-proof
convention, 10 October 2026). `tools/check-docs.js` holds the Markdown to
the disk: every relative link in this README resolves, no Markdown file
carries a second front-matter block, and the counts above (the stops with
a frame and with a miss, the drives, the stops on the safari drive, off
it and on today's) match the page. CI runs all three.

The engine descends from the author's one-file quest engine,
[four-islands-quest](https://github.com/dermot-r-cochran/four-islands-quest):
the same transcript, the same look-at row, the same structural saves,
the same daily seed. The situations, settings and rules come from the
author's photography portfolio and its field notes. The hosted prototype
that prompted this one is a different program with its own limits; this
is not a port of it.

## Licence

The engine is MIT (`LICENSE`); the tutorial content — the stops, the
lessons, the notes — is CC BY 4.0 (`CONTENT-LICENSE.md`); the
photographs are CC BY-NC-ND 4.0 (`LICENSE-PHOTOS.md`), the portfolio's
own terms. Fork the engine and write your own drive; a drive you write
is yours alone, and a fork that drops the pictures loses nothing the
game needs.

`provenance.json` lists how each picture and clip here was made
(generated, photograph, composite and so on), with its IPTC digital source
type and the record that says so. It covers the files as they stood on 21
November 2026, which are not re-tagged; a generated or altered file added
from now on also carries the tag in the file itself, where the format
allows.

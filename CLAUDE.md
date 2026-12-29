# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with
code in this repository.

## What this is

A one-file browser tutorial game about wildlife photography. Open
`index.html` in any browser: no server, no build, no dependencies, no
network, no framework, and no pictures but the author's own photographs
after a verdict. The player makes the decisions a
photographer makes in the field and the page develops the frame they would
have got, names the lessons, files the frame under a category and, if it
is a keeper, tags it against three competition rulebooks. Progress saves
to localStorage.

It began on 2026-09-13 as *a new photo safari tutorial game based on ideas
from several existing repos* (Dermot's direction), after a prototype made
elsewhere with its own limits. It is not a port of that prototype. A link
to the prototype sat on the About card and in the README for one day,
2026-09-13, and came out on 2026-09-14 at Dermot's direction: the prototype
is more visual but too simplistic, so this tutorial does not point at it.
On 2026-09-19 he retired the hosted prototypes altogether: they are not
named or linked anywhere in this repository.

## Status: open for field lessons only

Frozen on 30 November 2026, except for real defects and new lessons from
the field, and confirmed on 29 December 2026 (Dermot, verbatim: *"freeze the Range and keep the tutorial open for field lessons"*, the Range being this game's
sibling). What lands here is a lesson an outing taught that the game does
not cover yet, as a stop (*Adding a stop*), and bug fixes. No other
features, no polish, and no next-improvement read, unless Dermot asks.

## The prime directive

**Everything the player can meet lives in the data structures at the top of
`index.html`'s script, and the engine below them never needs editing to add
a stop.** Preserve that; the rules below follow from it, and they are the
`four-islands-quest` rules, which this repository inherits whole:

- **No dependencies, no build step, no network calls, no framework.** Not in
  the page, not in the tools. `tools/check.js` runs on the Node that ships
  with the CI runner and installs nothing.
- **One reviewable file.** The game diffs cleanly in git because it is plain
  literals in one place. Don't split it, minify it, or move content into
  JSON the page fetches.
- **Never rewrite `index.html` programmatically.** Author by hand or with an
  assistant. The check reads the script by loading it into a bare VM
  context — no `document`, so the page never boots — and calls the model
  through the `SAFARI` export at the end of the engine's pure section.
  `tools/check-play.js` runs the same script a second time with a stub
  document, so the page section below the export is played too (see *The
  page is played without a browser*); it reads nothing out of the file but
  the element ids, and the page gets no test hook.
- **The verdict is words; a photograph comes only after it.** Twenty-seven
  stops carry a `photo` — the author's own frame from that outing, at portfolio
  site size under `images/` — rendered as a comparison card *after* the
  player's verdict, never at the top of a stop (it would answer the
  framing decision) and never as the result (one picture cannot stand in
  for every outcome). Dermot's ruling, 2026-09-13, on *add existing photos
  as illustrations or would that be confusing?*: the card only. The page
  works without the files — a missing picture hides its own card — and
  `tools/check.js` requires every picture to be shown at a stop and every
  `photo` to have a file, title, alt and caption. The site JPEGs carry no
  EXIF, so the card states no settings; do not invent them. Only the
  author's own photographs, copied from the portfolio, under its licence.
- **A stop may carry a `miss` beside its `photo`** (Dermot's direction,
  2026-09-15: his photographs, *especially the near-miss failures*, may be
  reused in the tutorial, *especially if there are both positive and
  negative examples of the same scenario*). The miss is the author's own
  frame of the same scenario got wrong; after the verdict the frame the
  player's own settings made renders first and large (*The frame you got*
  for a keeper, *The frame you took* for a technical miss) and the other
  sits small beneath it (*the frame the other setting gave* / *the frame
  the right setting gave*) — Dermot's option 2 of 2026-09-27, replacing the
  side-by-side pair that led with the miss whatever the verdict. A frame
  kept out for what it shows counts as got, since the settings were right.
  Where both frames were taken on settings the player did not choose
  (the `dawn` stop: both on yesterday's dial), the stop's `pairLeads`
  names the two, the photograph first, whatever the verdict (Dermot,
  2026-10-16), so the card never calls either *the frame you got*.
  A miss never stands without the photo it answers (the check holds
  both). A miss may come straight from the archive, unpublished, at site
  size, under the same licence; its caption may state the settings it was
  taken at, because the point of it is the settings. The first pair is
  `sixtieth`: the 1/60 s dawn run at Nairobi beside *The Break*.
  **A frame the portfolio unlisted for quality is a `miss`, never a
  `photo`** (Dermot, 2026-10-23: *pull in more photos from my site as
  needed, including unlisted as negative examples*; the portfolio's own
  rule is that its unlisted pages are the negative examples of its bar).
  *Vulture Landing*, unlisted for wing edges moving and the head in
  shadow, moved from the vultures stop's photo to its miss that day,
  beside *Vulture in Flight*. Before adding a `photo`, check the
  portfolio page carries no `unlisted: true`; a page unlisted only as a
  duplicate may still be a photo.
- **One `photo` is not on the portfolio** (Dermot, 2026-11-06, *Yes, DSC_6118*):
  *Cheetah at f/8* at the `thicket` stop, from the same morning and lens as
  the f/36 lion, chosen as that frame's positive and copied from the card at
  site size. Its caption says it is a different animal in better light.
- **A `photo` may carry `alternates`**, frames of the same scene a moment
  apart (Dermot, 2026-11-03: if a stop is shot twice, it is fine to show
  slightly different frames each time). Each press at the stop shows the
  next frame in turn (`frameFor`, counted by the press's place in the
  history, so a transcript replays what it showed), and the check holds
  each alternate to the photo's rules. The first is the `dusk` stop:
  *Lion Portrait at Dusk*, then *The Coalition*, seven minutes later. The
  portfolio unlisted that page only as a near-duplicate of *The Watch*,
  which is why it may still be a photo here.
- **A card may disagree with its stop's verdict**, as long as the caption
  says so (Dermot, 2026-09-15, on *Two and a Half Seconds* at the `woodland`
  stop: "I like the two-and-a-half-seconds as a creative shot despite the
  blur"). The verdict is the rule for the picture the stop is about; the
  card can show what the author kept when the rule was broken on purpose,
  and the caption names the tension rather than hiding it.
  **A stop carries a photograph only if the frame reads on the card**
  (Dermot, 2026-09-15: *drop the photo from the balloon stop* — the
  balloon was a speck in a flat sky, so the stop now has no card; ten
  stops carried one until then). A frame that was learned on but does
  not show its subject at card size is left out rather than captioned
  around.

## The register

**Written by a novice for other novices and younger photographers**
(Dermot, 2026-09-13: *I am a novice teaching other novices or younger
photographers, not claiming to be an expert (yet)*). The lessons are what
one photographer learned, usually by getting it wrong first; the
photographs are the frames it was learned on, captioned as such — *the
frame this stop was learned on*, never *the right answer*. Keep that
voice: no claims of expertise, no judging register, and where a photograph
differs from its stop (a different hour, a different animal) the caption
says so.

**Advice, not orders** (Dermot, 2026-09-28, given for the statistics course
and extended here at his *Yes please*: *don't tell the reader or student
what to do, but offer advice, wisdom and general principles*; *the softer
tone is more effective for teaching, at least for advanced topics*). A
coaching line says what happened and what the light or the subject was
asking for; it does not issue instructions. *The motion is worth reading
before the light*, not *read the motion*. The controls help and the
README's how-to-play steps describe the game's controls and are not
teaching, so they may still say press and shoot.

**Lessons learned from now on may be worked into the tutorial** (Dermot's
standing direction, 2026-09-13). When a day in the field adds to or
corrects an entry in the portfolio's `FIELD-NOTES.md`, or a site rule
changes, the tutorial may take it up without being asked: a new stop, a
new option at an existing stop, or a corrected threshold in the model, in
the same register and with the same discipline — the situation was real,
the number has a note behind it, and `tools/check.js` still passes. Say
which note it came from. The tutorial is a work in progress by design and
may say so.

## The model, and where its numbers come from

The engine's pure section (`assemble`, `expose`, `develop`, `eligibility`)
is a small model of a real camera and the rules the author's portfolio
runs on. Its thresholds are those of the author's field notes and site
conventions in `dermot-cochran-photography` (`FIELD-NOTES.md`, `STYLE.md`
and the category and competition sections of its `CLAUDE.md`), restated
here as tutorial content:

- A 14-megapixel crop sensor with 5.0-micron pixels: diffraction softens
  from f/11 and is obvious by f/16; at 1:1 the effective aperture doubles.
  ISO 400 clean, 800 fine, 1600 chroma noise a vivid picture control
  amplifies, 3200 a last resort.
- Auto ISO behaves as the notes say: in A it holds ISO 100 until the
  shutter would drop under the floor, raises ISO to the cap, then lets the
  shutter lengthen; in S and M it raises ISO to reach the exposure and stops
  at the cap, leaving the frame dark rather than blurred.
- Motion needs: flying 1/2000 s, running 1/1000 s, walking 1/250 s; a still
  subject hand-held 1/(focal × 1.5) with two stops from the stabiliser; on
  a support, anything faster than 1/2 s for a subject that stirs (the caps
  move); mirror slap between 1/15 s and 1/2 s unless live view.
- Depth of field from the thin-lens approximation with a 0.02 mm circle of
  confusion; thin when it is under six tenths of the subject's depth.
- Vivid clips white plumage first and blows an already-saturated channel;
  in hard light or at high ISO it crushes shadows and amplifies noise.
  Standard on a landscape is *flat* only in kind light at a clean ISO —
  in harsh light or at ISO 1600 it is the right call, the style guide's
  third reason to switch, so the finding is gated off there (2026-09-20).
- Category: what the subject is, not what it lies on — a wild lion on a
  track is Wildlife; a balloon, a rail or distant watchers make a frame
  Documentary; a plant is Macro at 1:1 and Nature below it.
- A background softened afterwards (`frame.processed`) and a subject
  moved for the frame (`frame.disturbed`) are each out of the nature
  sections and the world awards alike, and enter the open competition
  only — the jacana's page carries the club tag alone for exactly this,
  and the federation's definition puts the subject's welfare before
  the photograph (both 2026-09-21, with the four stops below).
- Eligibility, by rulebook: the camera club's open competition takes
  anything that is the entrant's own work (its nature rounds follow the
  federation's definitions, so `DCC` is the open competition only — Dermot,
  2026-09-15: a baited eagle is allowed in DCC open but not DCC nature); the world nature awards bar captive animals and
  baiting but not built environments, feral animals or gardens; the
  federation's nature section bars any human element except a scientific
  ring, plus cultivated plants, feral and domestic animals and baiting; its
  wildlife section adds wild and free. A built place counts as a human
  element whether or not a tell names it, and so do distant figures left
  in a loose frame (Dermot, 2026-11-01, *Yes, all (a)*; no shipped stop's
  tags moved). Baiting bars a frame from the
  nature *and* the wildlife competitions alike (Dermot's correction,
  2026-09-13: *the fishing eagle baited would also be excluded from most
  wildlife competitions not just nature*) — the tags always did this; the
  words now say it. Recognisable people and mating sequences are not
  published at all.

- **Two bodies, one lens on each, chosen before the day** (Dermot's
  direction, 2026-09-20: *allowed to choose the camera body and lens
  combination at each stop, but no swapping or changing lenses in the
  field; the main camera and companion camera are chosen before each
  drive, walk or hide starts* — the field notes' own two-body split, "no
  lens changes in the wet and no dust on either sensor"; the same day,
  verbatim: *This does not count against the number of questions or
  decisions at each stop*, and the four combinations — *DSLR crop sensor
  plus 18-400mm autofocus, Mirrorless crop sensor plus 150-500mm auto
  tracking, DSLR crop sensor plus 70mm macro, DSLR crop sensor plus 50mm
  prime autofocus*). `BODIES` holds the DSLR and the mirrorless; `KITS`
  those four combinations, each with the label the page shows (the
  75–240 stays on the shelf, as the notes have it);
  each route carries a default pair on different bodies — or one body
  only, `companion: null`, the day the second stayed at home (Dermot,
  2026-09-21, option 1 accepted: Tenerife was done with the 18–400
  alone), when the card asks for the main camera only and the stops
  show no in-hand row — and the player
  picks their own on the *Before you set out* card — which opens the
  route, with its title and line, before the first scene is written
  (Dermot, 2026-09-21: *with the choice of location but before the
  description of the first scene*); setting out is what opens the first
  stop, and the card proposes yesterday's pair on that route where there
  is one, else the route's default (Dermot, 2026-09-21, *Option 1*: next
  day is a fresh choice of kit on the same route, with yesterday's pair
  proposed; the day record carries the pair) — then which camera is in
  hand at each stop — a choice beside the questions, never one of
  them, recorded in the transcript and on the frame. The lens on the
  camera in hand gives what it can of the focal length an option reaches
  for (`reach`, `wideEnd`, and `tiny` at half the size or less) and
  focuses as close as it does (`notMacro`, at `CAMERA.closeFocus`, about
  1:4, for any lens not marked `macro`); the body decides whether there
  is a mirror to thump. Presets and options name a focal length, never a
  lens. A stop's `kit` is the one it was learned on (the zoom unless it
  says); the check develops every path on every kit, requires a keeper on
  the stop's own kit and on one of the two its route carries, and holds
  every route's pair to two bodies. What is *not* modelled, because no
  note has measured it: the mirrorless's high-ISO advantage (it scores on
  the DSLR's thresholds, and the caveat says so) and whether the macro
  and the 150–500 are stabilised (unset scores as the zoom does; the 50
  mm and the 75–240 are marked unstabilised from the notes).

**The dial habit is the DSLR's** (Dermot, 2026-10-18: *M for macro, A
for walking around, S for shooting birds. This only applies to* the
older crop-sensor DSLR *and similar camera bodies*). The game says so in
the woodland afterword, the folded caveat and the README, and does not
claim the habit for the mirrorless, whose own dial use no note records.
The presets themselves state their numbers and still develop on either
body; only the mnemonic is scoped.

Change a threshold only when the field notes change; say which note.

**The numbers are one camera's** (Dermot, 2026-09-13: *my tutorial
instructions are specific to my own range of Nikon cameras and might not
generalize*). The game says so on the Camera card and in
the README rather than pretending otherwise (the card shows the one line
`CAMERA.caveatShort` and folds the full `CAMERA.caveat` under *Why these
numbers?*, Dermot, 2026-10-16): the thresholds belong to the
author's older crop-sensor body, the decisions carry over, and a
reader with another camera checks the thresholds against their own. Keep
that caveat visible; don't generalise a number to make it sound universal,
and where a term is one maker's (*picture control*, *vivid*) say what other
makers call it.

**No makes or models** (Dermot's rule, 2026-09-17, made for the range game
and applied here the same day: he is transparent about his gear on the
photography site, but does not want the tutorial or the game to carry any
implied product endorsement or criticism). The camera is "an older
crop-sensor DSLR", the lenses are their focal lengths, and no maker or
model name appears in the page, the README or the check's messages. The
quoted direction above keeps its wording because it is his words, not the
tutorial's. The site JPEGs under `images/` carry no EXIF, so nothing leaks
that way.

## Adding a stop

Add an entry to `ENCOUNTERS` (light, subject, frame, presences, examine,
enter, decisions, note, afterword, and `kit` if it was learned on
something other than the zoom), add any new examinables to `EXAMINE`
and any new finding the engine raises to `LESSONS`, and list the stop in
a route in `ROUTES` (today's drive picks from the safari route's stops by
itself, so the day stays one day; home ground is its own walk). **An
arranged encounter is not a stop on a game drive** (Dermot's direction,
2026-09-20: *the fishing eagle tutorial stop should not sit in the middle
of a normal game drive and neither should the giraffe centre*): the boat
on Lake Naivasha and the Giraffe Centre are the route `arranged`, *Off the
drive*, between the safari day and home ground, and out of today's pool.
A new stop where the animal was fed, called or fenced goes there, not on
the safari. Every stop is on exactly one route of its own; the check
fails a stop on none or on two.
**A stop asks two or three questions, each with two to four answers**
(Dermot's ruling, 2026-09-20, verbatim: *Two or three questions, each
with two to four options* — settling the day's sequence, which began
from his 2026-09-19 *max two questions with three options each for each
stop* and his 2026-09-13 *always have at least two or three choices for
the camera settings at each step*). The check fails a path with fewer
than two questions or more than three, and a question with fewer than two
answers or more than four. Inside those bounds the third question and the
fourth answer are ordinary, not exceptional (Dermot, the same day: *I did
mean generally where the lesson would benefit or the extra choices look
reasonable*) — add one wherever it teaches something or is a choice a
photographer at that stop would plausibly have had, as long as each
alternative still costs something real in the model. The first fourth
answer is the hyena's, the dawn's manual numbers left on the dial beside
the three it already had; on his *Approved* the same day the 19 September
cut's material came back where it fitted — the lion's ISO as a third
question and its off-track framing as a fourth answer, the topi's wide
end as a fourth answer, Kilimanjaro's camera as a third question with the
noon manual miss as its fourth answer, and the woodland's Auto-ISO tripod
run as a fourth answer; the minimum gave the dusk lion its second
question the same day — the second lion the card already
shows, and what depth costs at dusk (f/16 on the beanbag lands the
shutter where the mirror's thump reaches the frame). **The second question may vary with
the answer to the first** (Dermot, 2026-09-20): an option in the first
decision may carry `then`, a question of its own with the same shape,
asked next in place of the stop's second decision; options without one
fall through to it, and a stop whose second decision is only ever reached
by `then` need not list one. `decisionsFor(enc, choices)` is the one
place the path is worked out — the renderer, `assemble` and the check's
`combos` all go through it, and a `chosen` history entry carries the
choices before it so a transcript replays the question as it was asked.
The first branch is Naivasha (Dermot, 2026-09-20: *Naivasha branch
accepted*): after *Ask him not to*, the second question is the wait's
own — a bird that sits is a different problem from one coming down on
a fish — while the throw paths keep the stop's shared camera question.
The second is the balloon: with the balloon panned off, the sky is the
picture and the second question is the dial, which is where *Flatter
than the house look* is reached. The check also holds the walk to its
shape on a made-up stop. Every lesson is reachable since 2026-09-20 —
*Overexposed* by the hyena's dawn manual numbers left on the dial, a stop
bright at EV 14, its fourth camera answer — and the check's never-raised
warning should stay at zero; a lesson allowed to sit unreachable is a
decision to retire it. Each alternative costs something real in the model —
ISO spent on a speed the subject did not need, diffraction bought for
depth the distance already had, a hand's width of focus at three metres —
so the verdict has something to say about it. Where a stop had three
questions, the one whose lesson another stop already carries went (the
topi's lens, the lion's ISO and its off-track ask, the mountain's camera);
where a question had two answers, a third was written from the same
outing with its own cost (a meter split between sky and subject, the
`halfway` lesson; a `neutral` picture control, which decides nothing and
costs a raw pass; a shutter floor raised halfway to the birds setting; a
stranger's child laughing; the lioness walking; the boat and the bucket
kept in the frame; the wide end with the subject a dot). The woodland's
three answers carry four lessons between them, so that none of the mode,
wind, mirror-slap and macro-diffraction lessons became unreachable: the
aperture-priority option pins ISO 100 so A runs the shutter out to a
second and the caps move, and the f/22 option is focused through the
finder, so the mirror's thump lands beside the diffraction.

**A stop is tried again until it yields a keeper, or abandoned at a
price** (Dermot's direction, 2026-09-19: *do not allow a drive on until
lesson is learnt or else count it as 10 shots if that stop is
abandoned*, replacing the 2026-09-13 *Try again* beside *Drive on*).
After a verdict that is not a keeper the page offers *Try the stop
again* and *Abandon the stop*, and nothing else; *Drive on* appears only
from a keeper. A `retry` history entry winds the stop back to its first
decision, the earlier frame stays in the transcript as part of the
record, and the contact sheet and the endcard count only the last frame
pressed at each stop (`latestFrames`). An `abandon` entry moves the
drive on without a keeper: the stop's line reads *abandoned after 2*
and the card counts it among the stops abandoned. (From 2026-09-19 to
2026-09-21 an abandoned stop cost ten strokes on a golf card; the price
went with the card.) The check holds `ABANDON` to a label and words and
to having no price.

**Starting a route again is the next day on it, and the day's card is
kept** (Dermot, 2026-09-19: *The Restart Drive button should be Next
Day, Tomorrow or similar*, then, asked whether the day is cleared or
archived, *Option 1 agreed*: a card per day, kept; the transcript not).
The About card's button reads *Next day on this drive* (or *walk*, the
route's own noun). On confirming, `archiveDay` writes the day's record —
the date, the scorecard line and each stop's line with its category and
tags, never the transcript — to the front of that route's past days
(the route's own key since 2026-11-24, newest first, `NEXT_DAY.keep` of
them), and only if a shutter was pressed; then the route's state is cleared. *Past days*
renders under the contact sheet as one `<details>` a day, the date and
the card on the summary and the stops' lines inside. The words are
`NEXT_DAY` in the data section beside `RETRY` and `ABANDON`; the check
holds the label and confirmation to `{noun}`, the heading to existing
and the keep to at least one.

**The contact sheet is a plain count** (Dermot, 2026-09-21, option A of
three, on an endcard reading *14 strokes for 13 stops — 1 over par* with
six of the thirteen stops unfinished: *not sure that golf analogy still
holds*). The golf card of 2026-09-13 (*the game scoring is a bit like
golf; a keeper on the first shot is a bit like a hole-in-one*) had
scored every press as a stroke against a par of one a stop; an open stop
cost one like a keeper, so a half-finished drive read as near par, and
par of one press a stop rewarded a frugal shutter the tutorial argues
against. What survives is the hole-in-one nod. The sheet's top line and
the endcard now read *13 stops, 7 keepers, 6 first time, 2 abandoned*
(the last two only when non-zero); each stop's line reads *keeper first
time*, *keeper in 3*, *folder after 2* (a stop still open) or *abandoned
after 2*. The words live in `SCORE` in the data section; the arithmetic
in `pressesAt`, `scoreLine` and `scorecard`; the check fails if strokes
or par come back. Past days archived before the change keep their old
card text; the record's fields are now `stops`, `keepers`, `firsts`,
`abandoned`.

**A frame that is not a keeper says why** (Dermot's direction,
2026-09-13). Every finding the engine raises is marked as one that
*sinks* the frame (one for the folder), one that *bars* it from the site
altogether (a recognisable person, a mating sequence), or neither; the
verdict opens with *Not a keeper: …* naming the sinking findings, those
findings are set in the drop colour and come first, and the contact sheet
carries the same names in brackets. The findings that neither sink nor bar
follow under a small *Worth noting* label (Dermot, 2026-10-16), so a
keeper with advice on it does not read as half a failure; that is display
only, and changes no verdict. A new finding that should sink a frame is added
with `"sinks"` (or `"bars"`), never by setting the flag beside it; the
check fails a non-keeper with no such finding and a keeper with one.

**A frame that is not a keeper is tagged for nothing** (Dermot's
direction, 2026-09-14: *if an image is not a keeper then do not suggest
competition tags*). `eligibility()` returns no tags unless the frame is a
keeper; the verdict's *Filed as* line keeps the category and says the
frame is entered nowhere, the contact sheet shows the category without
tags, and the endcard's eligible counts are therefore counts of keepers.
Until this ruling only a frame barred from the site lost its tags, so a
motion-blurred lion still read as eligible for four competitions. The
check fails a non-keeper carrying a tag, and a keeper without DCC, since
the open competition takes any keeper.

**Four stops from the portfolio's own notes, 2026-09-21** (Dermot's
*yes these all sound good* on a survey of the 199 pages against the
game): the fallow deer at the park's fifty metres in mist, from the
19 September field note — the lens decided at the car, mist as soft
light, and the 2025 morning lost to a dial nobody checked; no photograph
then, since the note says the crop is soft at web size (on 2026-10-31,
at Dermot's *Yes, write it*, the rut gave it one: *Reading the Air* at
the long end, with that soft 50 mm crop of 19 September as its miss) — the tufted duck that
surfaces where you were not pointing, the great black-backed gull chick
on the boulders with its parent watching, and the jacana in grass the
same colour, whose background was softened on the computer. **A lesson may be taught
at more than one stop** (Dermot, 2026-09-21: *reinforcing the same lesson
with additional scenes is fine*) — a page whose only claim was a second
example of a lesson already in the game is a candidate, not a duplicate,
as long as the situation was real and the note or the frame says what
it teaches. Four came in on that ruling the same day (*sounds great*):
the pelican that swam up to the same boat, on *Off the drive*; the
flamingos under the flat cloud that held their reflections, at
Amboseli; the ostrich the lens could not find in the haze, on the first
Nairobi drive — with a new frame flag, `hunting`, for a shutter pressed
before the lens had settled, which sinks the frame; and the single sloe
at the reservoir hedge, learned on the macro, which looked like macro
work and measured at one to seven. **City walks go as far as
the animals in them** (Dermot, 2026-09-21, *option 1 approved* of two: an
urban wildlife walk, not architecture): the route `city`, *Two cities* (retitled the same day at Dermot's
*option 1 accepted*: a route is a set of stops, not one walk, and no
fictional city is invented to join two real ones),
holds the hyrax on the museum's coffee machine and the pigeon on the
café tray, the first stops to file as Urban Wildlife; a `built` frame
raises the `urban` note, and the buildings themselves stay out of the
game — architecture would be a second tutorial inside the first. **Monochrome is not a field decision** (Dermot, 2026-09-21: *mono
would be editing post trip unless it is a lesson on how to rescue an
image with high ISO, for example*), so the game has no mono axis and
will not get one; the one place it belongs is as a rescue, and it is
there — the ISO 1600 and 3200 lessons and the coaching tip say that
chroma noise is colour and a monochrome conversion at the desk takes
the colour out of the grain, a rescue and not a plan. A stop built on
that rescue waits on a frame the portfolio says was one; none of the
mono pages says so yet. Left
for later from the same survey, each needing an engine axis first: the creative stack of a miss (ghost
herd), a slow shutter chosen for propellers (the wingwalkers), and a Tenerife
landscape walk — six pages, no notes, and on 2026-09-21 Dermot could
recall nothing of the decisions behind them (*nothing that I can
remember*), so it stays out rather than be invented; it was one or two
days on the 18–400 alone, which is what the one-body route exists for,
and a return visit with a note per frame would put it in. A hide route waits on a hide morning with a note behind it.
A macro route waits the same way, on a macro day with the 70 mm and a
note behind it (Dermot, 2026-10-23, *option 1* of three): the two macro
stops stay on *Home ground* until then and move into it when it comes,
and no lens the author does not own is added to make one, since it would
have no note, no frame and no place on a card that says the cameras are
his. The other two options were a line in the sloe's afterword on what a
true 1:1 would have needed, and an imaginary lens marked as such.

Then `node tools/check.js`: it develops every combination of the stop's
options, requires at least one to be a keeper, holds every finding to a
lesson and every tag to a rulebook, refuses a decision with a single
option, holds every non-keeper to a finding that says why, and holds
every non-keeper to no tags at all. Prose is general-audience, in the
register of the existing stops; every situation so far is one the author
was actually in, and the animals did what they did.

## The page is played without a browser

Added 2026-11-06 on the next-improvement question, after the sibling
`photo-safari-range` did the same on 2026-11-05 and found three flaws in
its page section. Everything below the `SAFARI` export — the kit card,
the in-hand row, the questions, the verdict box and its photograph, try
again and abandon, the contact sheet, the saves, the next day and the
past days, the endcard — had no test, because `tools/check.js` loads no
document; the README promised each of them with nothing behind the
promise. `tools/check-play.js` runs the same script with a stub for the
browser: every element the HTML gives an id (parsed from the markup, with
its `hidden`; an id the page gives an element it makes, the kit card's
selects, is found in the tree, as in a browser), elements that keep what
is written to them, a `select` whose value is its selected option's, a
localStorage in memory, a `confirm` the check answers, and a
`window.scrollTo` that only remembers it was called (as `scrollIntoView`
remembers its element, since 2026-11-08). It then plays every route: the kit
card proposes the route's pair and refills the companion's list when the
main camera changes; setting out writes the pair and opens the first
stop; a look is written once however often it is pressed; the companion
reaches the camera card and the main camera comes back; a frame for the
folder names what sank it, is entered nowhere, and offers try again and
abandon and nothing else; a barred frame is not published and its sheet
line carries no category; a keeper's tags are the model's and expand to
their rulebooks' names, its note and its findings are on the page under
*Worth noting*; the frame the stop was learned on comes after the verdict,
the player's own frame first and large beside a miss (and `pairLeads`
where the stop names them), the second frame on a stop shot twice; an
abandoned stop reads so on the sheet and the drive moves on; the endcard
carries the route's words, the card and the way to the next drive, and
the route's day survives a switch away and back; a page reopened on the
same store comes back to the same route with its frames; the next day
asks, does nothing when declined, and when agreed puts the card under
the local date with a line per stop, clears the transcript and the
sheet, and proposes yesterday's pair (the city walk sets out on the pair
swapped so there is something to remember). Which paths are keepers it
reads from the model through the export, so a stop that changes is still
played right. Sixteen mutations of the page section (a folder frame
allowed to drive on, the pair swapped, the save dropped, the day never
archived, the alternates never shown, yesterday's pair forgotten, a look
written twice, a folder frame tagged, the photograph above the verdict,
abandon not moving on, the next day without asking, the endcard's button
gone, the companion not reaching the hand, the note dropped, *Worth
noting* gone, the wrong route after a switch) each failed it. Its first
run on the shipped page found no flaw. The stub lives in the tool, and a
new document API the page section uses is added to the stub when the
check fails with a TypeError naming it.

**The page picks up where the last action left it** (added 2026-11-08 on
the reader's question, asked after the check above: what does a player
meet that the check does not?). A page reopened mid-drive, or a drive
come back to from another, rendered the whole day's transcript and left
the view at its top: on a home-ground walk two stops in, the next choice
sat three thousand five hundred pixels down a 768-pixel window, and a
fifteen-stop safari day would have been several times that. `renderAll`
now returns the element the last history entry wrote, and `resumeAt`
brings it to the top of the view — the stop just opened, the verdict just
read, a rulebook just read, or the endcard once the day is done — at
once rather than smoothly, as `boot` and `switchRoute` both do; a route
with nothing written yet opens at the top as before. Because the
photographs are lazy-loaded and carry no dimensions, one loading above
the landing would push it down, so the landing is held while they load
and let go at the reader's first wheel, touch, key or pointer. Nothing in
the data section, the model, the words or the order of the page moved.
`tools/check-play.js` holds it: the stub remembers what was last brought
to the top (and `window.scrollTo`, as the top), and the check reopens the
page after each route's first stop and asks that it landed on the stop
just opened, that a photograph loading afterwards puts it back there,
that it stays put once the reader has scrolled, that a finished day
reopened or come back to lands on its endcard, and that a fresh route
opens at the top. Seven mutations (no landing on boot, the first entry
instead of the last, the hold never released, no re-landing on a load,
coming back to a route going to the top, a finished day landing on its
last frame, a fresh route landing nowhere) each fail it, and the shipped
page of 6 November fails it fourteen times. The sibling engines
(`four-islands-quest`, `photo-safari-range`) open at the top the same
way; the fix is theirs to take up, not applied from here.

**The landing survives a reload** (added 2026-11-09 on the whole-repo
question, after the two things #57 left unmeasured were measured where
they could be). Headless Chrome and Edge, driven over the DevTools
protocol with nothing installed, on a home-ground walk two stops in,
the reader scrolled up to 1,000 px and the page reloaded: with the
photographs loading at once the browser's own scroll restoration put the
view back at 1,000 px once the page had its height, the stop 3,619 px
below, and with the photographs slowed to 1.5 s the page landed first and
the restoration undid it when they arrived. `history.scrollRestoration`
set to `manual` in `resumeAt` landed it in both, so the page now sets it;
a fresh route still opens at the top as before, by its own `scrollTo`.
The same runs with every photograph returning 404 showed Chromium's
scroll anchoring keeping the stop in place when a card hides, so the
failed-load pull-up #57 left open does not happen there; a re-landing
on a photograph's `error` was written and withdrawn on the counter-critic's
sort (no reader on the record meets it), and is Dermot's option if a
WebKit measurement ever shows it. `tools/check-play.js` gives the stub a
`history` that opens on `auto` and asks that the page turned it off; the
mutation (the restoration left on) fails it. Not measured: WebKit. No
Safari runs on this machine and installing a WebKit build was not within
this session's grant; restoration on reload is a behaviour WebKit shares,
so the fix is expected to carry. Nothing in the data section, the model,
the words or the order of the page moved.

**Today's drive keeps its day when the date moves on** (added 2026-11-24
on the whole-repo question). The past days were keyed by `saveKey`, and a
daily route's `saveKey` carries the date, so on *Today's drive* — the one
route whose endcard says to come back tomorrow — every past day went out
of reach when the date changed: a card closed with the button was under
yesterday's key, a day simply left and come back to was never closed at
all, yesterday's pair was never the one proposed (the ruling of
2026-09-21, which held on the four fixed routes only), and each date's
save stayed in the store for good. The shipped page of 21 November fails
the new check seven times. Three things changed, all in the page
section. The past days are the route's (`"photo-safari-" + id + ".days"`, which is the key the
four fixed routes always had, so no card of theirs moved). A daily
route's card is kept as it is played under `openKey` — the day, and the
record the button would have written, or nothing if no shutter was
pressed — and `closeEarlierDay`, called when the route is loaded, puts it
with the past days under the drive's own date once the date is another
one, and clears that day's save, as the button would have left them. It
is kept as played rather than rebuilt later because a rebuilt day would
be developed on whatever the safari pool had become by then. And the save
goes under the date the day was opened on (`day`), not the clock's at
each save: a page left open over the change of date had been writing
yesterday's answers under today's key, where a reload replayed them
against today's stops. The date is the daily seed's, UTC, the one in the
drive's title; the button still writes the local date, as before.
`tools/check-play.js` gives the stub a clock it can move by a day and
holds each of these; ten mutations (the days keyed by date again, the
earlier day never closed, the kept card not cleared, the save following
the clock, the old save left behind, a card with no shutter pressed, the
wrong date on the card, the card never written, the day not taken again
on coming back to the route, the card closed on its own date) each fail
it. Seen once in a browser as well, with a day's keys moved back a date
by hand. Not done: past days already written under a dated key by the
old page are not gathered up (nothing on the record says anyone has
any), and *Next day on this drive* on today's drive still starts the
same date's six stops again, which is Dermot's to word if he wants it
otherwise. Nothing in the data section, the model or the words of the
page moved.

**#60's two open points, ruled 2026-11-29** (Dermot, *All as
recommended*). On today's drive the About button reads *Today's drive
again* and asks *Start today's drive again? Today's card goes to the
past days, and the transcript is cleared. The stops are the same until
the date moves on.* (`NEXT_DAY.daily`, chosen by `nextDayWords`); the
four fixed routes keep *Next day on this {noun}*. And the About card
folds *Words used here*: a stop of the drive against a stop of light
(twice the light, by shutter, aperture or ISO; stopping down), and EV
as the scene's brightness in stops at ISO 100, with `describeEV`'s own
bands. `tools/check.js` holds the daily words (no *next day* in them)
and the fold's three parts; `tools/check-play.js` holds each route's
button and question to its own words.

## Publishing

`.github/workflows/pages.yml` serves `index.html` and `images/` from
GitHub Pages on every push to `main` (Dermot's choice, 2026-09-13, over a subdomain of the
photography site; a subdomain can point at the same Pages site later with
a CNAME). CI (`ci.yml`) runs the check on every PR and installs nothing,
and `tools/check-docs.js` beside it: the README's relative links resolve,
no Markdown file has a second front-matter block, and the README's counts
of stops, drives and frames match the page; and `tools/check-play.js`
(the page boots and every drive plays). Every capability the README
lists names the check in `tools/check.js` or `tools/check-play.js` that
proves it, or says "no test yet" or "not yet implemented" (Dermot, 10
October 2026); keep that true when a capability or a check changes.

## Licence

Engine MIT (`LICENSE`); the stops, lessons and notes CC BY 4.0
(`CONTENT-LICENSE.md`), like the demo world of `four-islands-quest`; the
photographs CC BY-NC-ND 4.0 (`LICENSE-PHOTOS.md`), the portfolio's own
terms, and excluded from the CC BY grant. The field notes the lessons
restate are the author's own.

## Work that needs the desktop

A Claude Code cloud session has this repository in a fresh container and
nothing else of Dermot's. It cannot read `F:\` (his photographs, the working
folder and its TODO lists), the local memory store, or a key that lives only
on his Windows machine, and the GitHub path it pushes through cannot publish
tags. **When a piece of work stops at one of those limits, the step that is
left gets an issue here labelled `needs-desktop`**, saying what is owed, the
exact command or file where it is known, and anything it waits on. A sentence
in a pull request body or in a session's closing report is not a record,
because nothing reads those again (added 2026-10-05 at Dermot's direction,
after a release tag in `star-rangers` sat unpushed for three days with a
sentence in a merged pull request as the only note that it was owed).

A desktop session lists the whole queue, across every repository, with
`gh search issues --owner dermot-r-cochran --label needs-desktop --state open`.
It checks the queue when it starts work, does what it can, and closes each
issue with a line saying what was done.

Two limits on what goes in. Issues here are publicly readable, so nothing
personal goes in one. And a decision that is Dermot's is not a desktop step:
it stays in the pull request that names it and does not take this label.

In this repository the usual case is **a frame the portfolio does not carry
yet**. A frame already on the portfolio can be copied from that repository by
any session; one that exists only as an original is on `F:\`, so a stop that
is waiting for it is a desktop step. Name the frame if it is known.

## Related repositories

The map of Dermot's public repositories and what crosses between them is
`RELATED-REPOSITORIES.md` in `dermot-r-cochran/star-rangers`; this section
names only this repository's own neighbours (added 2026-09-29 at his
direction, after a session had to discover a sibling by listing his
repositories).

- **`dermot-r-cochran/dermot-cochran-photography`** supplies both halves of
  this game: the frames under `images/` (copies at site size under the
  portfolio's CC BY-NC-ND terms, 34 at the time of writing) and the model's
  thresholds, restated from its `FIELD-NOTES.md`, `STYLE.md` and `CLAUDE.md`
  as *The model* above says. Copies, not links: a frame unlisted or re-edited
  there stays as it was here until someone copies it again, and the
  portfolio's pull requests say so when a frame this game carries changes.
- **`dermot-r-cochran/photo-safari-range`** is the sibling arcade, begun four
  days after this game. It shares the register rules (no makes or models,
  made there on 2026-09-17 and applied here the same day; advice after the
  fact, orders only in the moment) and the frames' arrangement, and
  deliberately not the scoring: this game retired golf for a plain count, the
  range runs on a clock with no stroke count, and neither should be made like
  the other. No code crosses; each has its own engine and check.
- **`dermot-r-cochran/four-islands-quest`** is where the prime directive above
  was written; this repository inherits it whole.
- **`dermot-r-cochran/applied-statistics-for-AI-engineers`** is the other
  one-file page in the account. *Advice, not orders* was given for it on
  2026-09-28 and extended here at Dermot's *Yes please* the same day.

# Per-volume notes (add to this as you learn)

General (all fathers2 imports)
- CCEL .txt flattens œ→oe (keeps æ); drops the opening single quote of nested quotations; compresses ". . ." to "...".
- CCEL silently corrects the print's own typos. Take the correction only for an obvious typo whose fix is certain
  (policy since 2026-11-14); otherwise keep the print's reading.
- New Advent is NOT an independent witness: it has the same OCR errors as fathers2.
- Original fathers2 footnote pages (with `<I>` and SPIonic Greek) are on Wayback:
  `web/2006id_/http://www.ccel.org:80/fathers2/<VOL>/footnote/fnNNN.htm`. They are a fallback witness for notes when
  ThML is garbled.
- Print small caps (MSS., chapter-opening words) → normal case.
- The auto-applied "split"/"spacing" hunks carry CCEL's own spacing ("( Matt. x. 38 );") and its page-break word splits
  ("impos sible"): check them before building and set those back to ours (a hand fix or a packet entry, which a
  re-run of merge.py keeps).
- Backtick opening quotes (`` `word ``) make most of analyze's hunks (CCEL drops the opening quote): drop those
  hunks from the packets before launching adjudicators (keep their ids in the WD), settle them with one hand fix
  per file (backtick → '), and give the adjudicators only the rest; check the leftover text-only hunks first. It cut one work's review items by ~80%.
- The diff can't see errors CCEL shares with ours ("it has" for "it is", a dropped "a", a stray period, a heading's
  note mark moved to its end); reviewers catch some near their sampled items. After building, word-diff the text
  against BOTH djvu OCRs of the print: a reading the two agree on against ours is a shared error to check on the image.
- After the build, check `unicodedata.is_normalized('NFC', …)`: notes rebuilt from ThML can carry oxia Greek.
- ThML can hold EMPTY `<note>`s beside the real ones (anf07): analyze pairs our markers with them, reporting the real
  notes as marker_missing and "drift". Remap `notes.refmap` in analysis.json to the real notes and empty `missing_markers`
  before building; the empty notes then drop out.
- Don't pre-decide notes as "thml" because ours equals ThML letter for letter (Greek transliterated): ThML's unspaced
  "i.e."/"G.B.S.", "…" for ". . .", lost words and Greek slips pass that test; in npnf111 the leads overrode ~1 in 4.
- A note mark with a space before a CLOSING quote (`"Discoursed,<sup>…</sup> " it says`) is a fathers2/build
  artifact: the print sets the mark against the quote. Find it by quote parity before `</sup> "`.
- Hunks you settle yourself (headings) can be cut from pK.json for the adjudicator, but put their decisions in dK.json and
  restore the full pK.json before `merge.py --review-prep`: it checks coverage against it and reads every packets/p*.json.
- Leads launching their own adjudicators/reviewers hit the concurrent-subagent limit and adjudicate or review themselves:
  list the files no fresh reviewer read and run one fresh-review pass over them after the leads (read the BUILT file
  against every page): in npnf110 it found ~50 shared ours/CCEL errors in 26 such homilies (lost paragraph breaks,
  italics, commas, "chief" for "thief", page-break splits "per petrated" that CCEL's split hunks carry in).
- analyze's end anchors (body and ThML) can land on another homily's identical doxology, or before the start: "could not
  anchor", or a ThML note range spanning neighbours. Require the end anchor after the start (a wrapper patching
  `common.locate`; standardization/collate/_chrys_matt/run_patched.py) and run validate through it too.
- A title line the fathers2 file lost, set after an editor's Preface in the print (with its own note), can't take its note
  as a marker on the `<h1>`: build numbers notes in ThML (print) order, so the marker order breaks. Restore the line
  as a custom body decision on CCEL's inserted-title hunk (leading `¶`) and point `markers` at it.
- prep refuses a file whose first version's header lacks `fathers2/<VOL>/` (the 2024 "augustine part 1" import of
  NPNF1-1, though its links show `npnf1-01-NN.htm`): call `prep.main()` from a scratch script with `detect_vol`
  patched, with `--vol` and `--scan`, and set the leaf ranges by hand.

anf01 (Apostolic Fathers, Justin, Irenaeus) — scan `antenicenefather01robe`, no extra OCR; leaf = printed page + 17
(`leaf.py --find` labels read 7 low). Dialogue with Trypho (n211-n287) collated 2026-12-03 (one lead, brief
standardization/collate/JUSTIN_DIALOGUE_LEAD_BRIEF.md): its file carried a duplicate Discourse to the Greeks after the
last chapter (removed before prep). Backtick-only and Title-Case-heading hunks (~900 of 1,360) were filtered out of
the packets first. The build's automatic dash hunks bring CCEL's SPACED dashes (` -- `): close them up. ThML Greek
has oxia accents and a separate breathing mark before capitals (NFC + hand fixes).

anf03 (Tertullian I-III) — scan `antenicenefather0003unse_h0u2` (1926 reprint; prep found it), extra OCRs
`antenicenefather03robeuoft` (1885) and `antenicenefather03buff` (1887; same printing). Against Marcion's first
printing, ANCL 7 (1868, `fivebooksofquint00tertuoft`, single column), is an independent setting of the same
translation: it settles the ANF printer's own misprints (begins/beings, "be because", Book 3's chapter "XXV" for
XXIV). prep's ThML note range takes in the neighbouring Book's first or last note: trim `th_lo`/`th_hi`.

anf04 (Tertullian IV, Minucius Felix, Commodian, Origen) — scan `antenicenefather0004unse_k0t2`, leaf = printed page
+ 11 (prep's `page_numbers` and `leaf.py --find` labels read one low); extra OCR `antenicenefather0004reva_q8u8` only.
Origen's De Principiis Preface and Books 1-3 collated 2026-12-08 by three leads (brief
standardization/collate/ORIGEN_PRINCIPIIS_LEAD_BRIEF.md); Book 4 is CCEL's restored text, not fathers2 (no collation).
- `ocrvote.py`'s 55% slice drops this work: slice the extra OCR to the work's own text in a private copy.
- Book 3 Chapter I prints Rufinus's Latin and the Greek in parallel columns; ours alternates Latin/Greek sections, while
  CCEL's txt and ThML run the whole Latin chapter, then the Greek (analyze: 255 "drifted" markers). Give that WD
  copies of the CCEL txt/xml interleaved section by section (config `txt`/`xml`): drift fell to 19 real ones. fathers2
  had pasted half the Latin §14 into the Greek §14, and lost both column labels from the headings.
- Errors shared by ours and CCEL were frequent (19 in Book 1: confined/confirmed, requiting/requiring, cloned/clotted).

anf05 (Novatian etc.) — scans `antenicenefather05robeuoft` (+ `antenicenefather05robe`); leaf = printed page + 11.

npnf101 (Augustine, Confessions; Pilkington 1886) — scan `selectlibraryofn01auguuoft`, leaf = printed page + 13 (its
OCR page labels read one low), extra OCR `aselectlibraryof01unknuoft` (double-spaced). prep needs the `detect_vol`
wrapper (General). Books 11-13 collated 2026-12-03, Books 5-9 2026-12-09 (five leads, brief
standardization/collate/CONFESSIONS_5_9_LEAD_BRIEF.md); Books 1-4 and 10 are CCEL restorations, not fathers2. Each
Book's ThML range starts with the previous Book's last note (a false "no marker"). ThML notes reported identical in
plain text still share errors with ours ("l Cor.", "Logos" for the print's Latin, lost italics): proof them all. A
word-and-punctuation diff of the build against both OCRs finds the errors ours and CCEL share (heart/heat, wiliest).
The Letters (one file, 2026-12-09) were not collated but rebuilt whole from ThML (fathers2 had Letters 96-269 as raw
OCR without notes); ThML's Letters text has its own OCR slips (51: Tortures/Tartarus, punting/panting, thou shall/shalt):
vote against the scan's page OCR + `aselectlibraryof01unknuoft`, and treat archive.org's `TheConfessionsAndLettersOfAugustin…`
(a different printing) and the fathers2 OCR as one witness: they share misreads.

npnf105 (Augustine, Anti-Pelagian) — scan id is MISLABELED `psychologybriefe05jameuoft` (really NPNF1 v5, 1887);
printed page = leaf − 77. Imports ended with the NEXT work's Retractations extract (fixed in 9e28284a). Check for
this in other NPNF1 volumes.

npnf106 (Augustine, Harmony etc.) — scan `aselectlibrary06unknuoft`, leaf = printed page + 17. Footnote-def drift
happened where the print sets one note number at several marks.
- Sermons on Selected Lessons of the NT (97 files, collated 2026-12-02 by 8 leads, brief
  standardization/collate/SERMONS_NT_LEAD_BRIEF.md): leaf = printed page + 17 (the OCR's own page labels from
  `leaf.py --find` read one lower). prep's leaf ranges are useless for one-sermon files (the volume's contents
  pages hit every title): set them from where each sermon's first and last words fall. Consecutive sermons share a
  leaf, so analyze reports the previous sermon's last ThML note as "no marker" in many files: move `th_lo` past it.
  Errors shared by ours and CCEL are frequent: "thou shall/will" for the print's "shalt/wilt", "thee" for "time",
  dropped doubled words ("that that", "had had"), lost clauses (Sermons 77 §9, 84) and commas. A note mark can sit
  on a section number ("27.<sup>…" in Sermon 21, which analyze then misses as a section start).
- Our Lord's Sermon on the Mount (Book 1 = leaves n19-50, Book 2 = n50-80; prep's ranges were wrong for both). Where
  one note number is printed at two marks (Book 2, p. 52), analyze maps the second mark to the first note and leaves
  the first unmapped: fix `analysis.json` refmap/missing_markers by hand before the build. Shared ours/CCEL errors
  (booty/body, ties/lies, hear/bear, a lost "enjoined") surfaced only in a word diff of the build against the leaf
  OCR, filtered to in-vocabulary one-word replacements and short insertions (column interleaving makes the rest noise).

npnf107 (Augustine, Tractates on John, Homilies on 1 John, Soliloquies) — prep picks `aselectlibraryn07augugoog`
(Google; cut margins); page images are far better in the Toronto copy `aselectlibrary07unknuoft`, leaf = printed page + 11
(`archive.org/download/aselectlibrary07unknuoft/page/nNNN_w2000.jpg`). Pages are two-column.
- Ten Homilies on 1 John (10 files, collated 2026-12-09 by 3 leads, brief standardization/collate/TEN_HOMILIES_1JOHN_LEAD_BRIEF.md):
  leaf ranges set per homily by hand. Augustine's Prologue (pp. 459-460) was in no file: restored into Homily 1. analyze
  reported false drift (Homily 6: 48 markers) when its context matcher failed on a run of markers: compare the text before
  each marker with ThML before fixing anything. Ours lost the print's body italics (Latin words, i.e.), which the token diff
  can't see: list ThML's body `<i>` and restore by hand. ThML writes "J.H.M."/"R.V." unspaced; the print mostly spaces them.
  The print drops closing quotes and sets "." for "," before lower-case words; shared ours/CCEL slips were mostly punctuation
  and shall/shalt, found by the reviewers' page reads, not the OCR diff.

npnf110 (Chrysostom, Homilies on St. Matthew; Prevost rev. Riddle, 1888) — scan `aselectlibrary10unknuoft`, leaf =
printed page + 25 (prep's page_numbers read one low); second OCR `selectlibraryofn10auguuoft` (the other djvu texts prep
caches are other volumes; `saintchrysostomh0010sain` is lending-only). prep's leaf ranges were the whole volume: set per
homily from each first sentence's leaf, ending at the next homily's first leaf.
- Homilies 1-90 (collated 2026-12-10 by 10 leads + a fresh-review pass, brief standardization/collate/CHRYS_MATT_LEAD_BRIEF.md):
  ThML's Greek for this volume has LOST EVERY ACCENTED LETTER ("ὁ το δικαου λγο"): never decide a Greek note "thml";
  read it off the page. CCEL (txt and ThML) lost whole passages and the notes on them in ~25 homilies (ends of 52, 57,
  78; openings of 53, 58, 79; mid-homily pages): the diff then aligns our text with unrelated CCEL text (52: 136 hunks)
  and ThML fuses or drops notes; keep ours, proof it on the page, and give the WD a private ThML/txt copy with the lost
  notes typed from the print (config.json points to it). fathers2 truncated 11 and 12 and lost a column of 86; its
  `<h2>Matthew Chapter N, Verse N</h2>` TOC lines (several wrong) became the print's "MATT. I. 17.—" lemma line.
  The 1851 LF text of the same translation (archive.org `34ALibraryOfFathersOfTheHolyCatholicV34`) settles print typos.

npnf111 (Chrysostom, Homilies on Acts and Romans) — scan `selectlibraryofn11auguuoft`; prep's `page_numbers` are wrong
(leaf 103 = p. 80): locate text with `leaf.py --find`. Printed pp. 28-29 are missing from that scan: read them on the 1980
reprint `saintchrysostomh0011sain` (leaf = page + 19), which with `aselectlibrary11unknuoft` is the extra OCR.
- Homilies on Acts 1-55 (collated 2026-12-09 by 7 leads, brief standardization/collate/CHRYS_ACTS_LEAD_BRIEF.md): leaf ranges
  set per homily from first/last words. CCEL's txt transliterates the Greek, so ~100 body spots of fathers2 ASCII Greek
  ("(epithdeiouj proj arethn)") made no hunk: grep for them after the build; ThML has the Unicode. Lemma lines normalised to
  "ACTS V. 17, 18.—"…"". Shared ours/CCEL losses: a whole printed line and a clause in Homily 18.

npnf112 (Chrysostom, 1 and 2 Corinthians; Oxford LF rev. T. W. Chambers) — scan `bwb_T3-CBR-003_12`, leaf = printed page + 19; extra OCRs
`selectlibraryofn12auguuoft` (the best; a later printing with some errors corrected, double-spaced) and `homiliesonepistl0012john`.
- Homilies on 1 Corinthians 1-44 and the Argument (pp. 1-2, in no fathers2 file) (2026-12-30): the fathers2 text was so poor (all notes lost, references
  written out, ~40 lost runs) that the base was CCEL's ThML with a word and punctuation vote of the three OCRs (`_chrys_1cor/conv.py`, `vote.py`, `apply.py`), not
  build.py. ThML shares many fathers2 losses, among them two whole paragraphs of Homily 32: list insertions of ANY length (`lost.py`), never only short ones.
  The 1839 LF edition (`homiliesofsjohnc04john` Homilies 1-24, `…c05john` 25-44) confirms the reset's misprints: diff against it (`lf.py`). References stand BEFORE
  their quotation. The image tool stops after ~100 crops in one agent: give each reader at most ~12 leaves.

npnf113 (Chrysostom, Galatians, Ephesians, Philippians, Colossians, Thessalonians, Timothy, Titus, Philemon) — scan
`bwb_T3-CBR-004_13` (1905 reprint; prep found it), leaf = printed page + 19 (`leaf.py --find` labels read one low); extra
OCRs `aselectlibrary13unknuoft`, `selectlibraryofn13auguuoft` (double-spaced words: collapse before searching).
- Commentary on Galatians (collated 2026-12-10, standard flow, 3 packets): the print sets references "(John xvii: 10.)"
  with a colon (CCEL: "xvii."): ~90 pure colon hunks pre-decided "ours". Each chapter opens on a centred "VERSE 1–3."
  line (fathers2: "Verse 1-3.-" run into the lemma). Most G. A. notes are spaced, but five are set "G.A.": fix per note,
  not by regex. fathers2 dropped ~11 paragraph breaks after lemmas and the Preface's two notes; 109 markers drifted.
- Homilies on 2 Thessalonians (5 files, collated 2026-12-22; prep's leaf ranges useless, set from ThML's `<pb>`: n396-n417):
  fathers2 lost every note and 11 printed lines; two more (Homily 4) are missing from CCEL too, so read every column on
  the image. The files close `</article>` before the end, so the build doubles it: one hand fix per file.
- Homilies on Ephesians 1-24 (collated 2026-12-22, one packet per homily, 6 adjudicators, 6 fresh page readers): fathers2
  had lost every footnote, and Homilies 7 and 8 whole lines (182 words in one place). The colon references run to about
  Homily 9, then "iv. 5" with or without a stop before the bracket (vote the OCRs). build.py puts a restored mark
  after closing punctuation and BEFORE a Greek word: compare each mark with its `thml_ctx` by script. Errors shared with
  CCEL came out of a trigram sweep against four OCRs of the print (a word or comma that all agree on, page breaks
  apart). The cached `selectlibraryofn13schaff` and `nicenefathers13unknuoft` are real extra OCRs of this volume.
- Homilies on 1 Timothy (18 files + the Argument, p. 407, in no fathers2 file; collated 2026-12-30, 5 adjudicators, 5 fresh
  page readers): leaves n426-n492 from ThML's `<pb>`. Every note lost; Homily 1 had lost eleven printed lines. From here on the
  print sets "(Phil. i. 18), and" without a stop inside the bracket where CCEL writes "(Philip. i. 18.), and": a five-OCR vote
  settles these hunks by script, but never "Cæsar"/"Caesar" (the OCRs drop ligatures). A dozen misprinted references: score each
  reference's KJV verse against the words quoted before it.
- Homilies on Colossians 1-12 (no Argument; collated 2026-12-30, 4 adjudicators, 4 fresh page readers): leaves n276-n340. All 238
  notes lost, no whole lines. Same reference style as 1 Timothy; most hunks settled by the five-OCR vote. The print itself sets some
  references one quotation too late (Homilies 3, 6, 7, 9): kept. A letter that lost its top ("how" read "now" by every OCR and
  CCEL) shows only on the page image; the Greek settles it.
- Homilies on Philippians 1-15 (collated 2026-12-30, n200-n274) and the Introductory Discourse, lacking from fathers2 and
  built from ThML: same flow as 2 Timothy, no adjudicators, eight page readers (~1.4 M tokens). All 169 notes were lost, no
  whole lines. ThML sets the notes' "J.A.B." closed; the print spaces it. CCEL shared "from our love" (your) and "how to be
  abused" (abased). The Greek (tlg2062.tlg160) settles "humanity" and "amiss", misprints for humility and remiss.
- Homilies on 1 Thessalonians 1-11 (no Argument; collated 2026-12-30, n342-n394): the 2 Timothy flow, one page reader per homily
  (~20 crops each, rendered beforehand; 1-2 minutes, ~1.2 M tokens in all): 62 more fixes, most of them the notes' "MS.", "N. T.",
  "E. V.", which ThML sets as "ms.", "N.T.", "E.V."; and seven lost paragraph breaks, three of them at a "Ver. N." or "Chap." label run
  into the paragraph before. All 136 notes were lost, no whole lines. The Greek (tlg2062.tlg162) settles "Wherefore!" (διὰ τί;) and
  shows that the two "Turn unto Me" (Isa. xlv. 22, xliv. 22; Homily 6) stand rightly.
- Homilies on 2 Timothy 1-10 (collated 2026-12-30, n494-n537): no adjudicators needed. All 128 body hunks were settled by
  the five-OCR vote and a look at the OCRs, the 130 notes taken from ThML, and the built files read whole against the page
  by five readers (two homilies each, ~0.88 M tokens): 51 more fixes, those in the body all errors CCEL shares ("Despise
  each" for earth, "would he better", the lost "I" of "I deeply lament"). ThML's "E.V.", "ms.", "Philip." are "E. V.", "MS.",
  "Phil." in the print. The print has eleven misprinted references or words: see the commit.

npnf114 (Chrysostom, Homilies on St. John and Hebrews, 1890) — scan `selectlibraryofn14auguuoft`, leaf = printed page
+ 20; its right page edge cuts line-final words, which fathers2 also lost ("know that [I] am"). A second, independent
OCR of the print is `aselectlibraryof14unknuoft` (or `homiliesongospel0014john`): the djvu texts prep caches for this
volume (`selectlibraryofn14scha`, `nicenepostnicene0014chaf`, `cu31924090834221`) are NPNF2-14, not this volume.
- Homilies on St. John (88 files, collated 2026-12-03 by 8 leads, brief standardization/collate/CHRYS_JOHN_LEAD_BRIEF.md):
  leaf ranges set per homily from its first and last words, each end capped at the next homily's start (the doxology
  phrases repeat). The print omits some section numbers (no [1.] in Homily 2, no [2.] in 22, 72, 77, no [3.] in 13 and
  86, only [3.] in 35). fathers2 doubles LXX references ("(Jer. xiii. 23, Jer. xiii. 23 LXX.)").
- Homilies on Hebrews 1-34 (collated 2026-12-10 by 7 leads, brief standardization/collate/CHRYS_HEB_LEAD_BRIEF.md):
  the page images read leaf = page + 19 here, and leaf 510 (p. 491) has garbage OCR; the sharper scan
  `homiliesongospel0014john` (leaf = page + 21) settles text cut at the binding or right edge. The series' Argument
  (pp. 363-365) was in no fathers2 file: rebuilt from ThML as `Argument.html`; its last note falls in Homily 1's ThML
  range. build.py turns `--` into an em dash only in body hunks: write custom note text with `—`.

npnf203 (Theodoret, Jerome, Gennadius, Rufinus; Jackson's Theodoret 1892) — scan `selectlibraryofn03schauoft`, leaf =
printed page + 19 (prep's page map reads one high); extra OCR `selectlibraryof03scha` (the other cached djvu texts are
other volumes; its words are double-spaced: collapse before searching). Theodoret's Dialogues (Eranistes) 1-3 collated
2026-12-08 by three leads (brief standardization/collate/THEODORET_ERANISTES_LEAD_BRIEF.md); prep blew every leaf range
to n178-570: set by hand (n180-201, 201-235, 235-264). Read Greek accents on `_w4000` page images.
- fathers2 dropped the work's Prologue (pp. 160-161) from Dialogue 1; speaker labels `<i>Orth.</i>-` (sometimes no
  period) made `<i>Orth.</i>—` by regex hand fix. fathers2 notes expand verse lists ("Rom. v. 15, Rom. v. 16") where the
  print has "Rom. v. 15, 16." and "I. Cor." (ThML "1 Cor."); the print sets œconomy, Irenæus, ". . .".
- Letters (n269-n367) collated 2026-12-22: five adjudicators, five fresh page-by-page reviewers. Mechanical note pairs
  (final period, "I. Cor."/"1 Cor.", expanded verse lists) and pure æ/œ or backtick hunks were settled by script in a
  packet of their own (half of all items), its sample divided among the reviewers. The print often separates verses by
  full stops ("ix. 20. 21."). Both scans' OCR drops ligatures (they read "prefects" for "præfects"): never settle æ/œ by
  an OCR vote. Checking every Scripture note against the KJV wording found twelve misprinted references.

npnf204 (Athanasius, Select Works and Letters; Newman/Robertson 1892) — scan `niceneandpostnic04unknuoft` (1891),
leaf = printed page + 93 or + 94 (it drifts: Discourse 1 opens on n399 = p. 305; `--text` and the image can be one
apart); extra OCR `selectlibraryofn0004henr`. Four Discourses Against the Arians 1-4 collated 2026-12-03 by four
leads (brief: standardization/collate/ATHAN_ARIANS_LEAD_BRIEF.md); prep's leaf range for Discourse 2 was blown to
n252-n504 by stray phrase hits and was set by hand (n440-n487).
- De Decretis collated 2026-12-08 (one lead, brief standardization/collate/DE_DECRETIS_LEAD_BRIEF.md): prep's range
  was blown to n241-n406 by a contents hit; the work is n243-n265. A section can run into the next chapter's
  italic summary (§28 `</i>28. This`): analyze lists it as a run-in.
- ~2,200 of the ~2,600 body hunks were backtick-only (General; ids in WD/backtick_hunks.json).
- A space stands between every note marker and the punctuation after it (`</sup> ,'`), where the print has none:
  one regex hand fix per file.
- Chapters can begin inside a section: the print prints "22 (continued)." after the heading (italic "continued"),
  once nothing at all (Discourse 2, Chapter XXII inside §72). The print prints two "18." in Discourse 2 and two
  "58." in Discourse 3 (the second "(continued)"): kept.
- Newman's long notes were truncated at their first Greek word; ThML has them whole but with broken entities
  (`υἱ&amp; 231·ν`): read the Greek off the image. analyze mis-mapped repeated words ("save the Son", Discourse 2).
- Defence of His Flight (n348-n358, leaf = printed page + 93; prep's range was blown to n396) collated 2026-12-03.
- On the Incarnation of the Word (n129-n160; the leaf images read one page off config's page numbers) collated
  2026-12-09, after converting the raw 2004 Word page (MsoNormal, `_ednN` endnote anchors with the number's digits split
  across `<sup>1<a>0</a></sup>`) to a fragment. Its NPNF sub-section numbers run on inside paragraphs: the Word page's
  breaks at them were false (43 joined by one regex hand fix, three shared with CCEL, so not in `para_extra`). §§4 and 5
  share one heading. The 558 case-only hunks of the Title-Case summaries were dropped from the packet.
- On the Opinion of Dionysius (n269-n280, leaf = printed page + 93; prep's range was blown to n119-n588) collated
  2026-12-10. The reviewer's page pass found 22 errors shared with CCEL (a missing "into", doubled "so", "confusions",
  eleven lost commas), more than the diff's own hunks of that kind: give every leaf a structure pass.

npnf205 (Gregory of Nyssa; Moore & Wilson 1893) — scan `niceneandpostnic05unknuoft`, leaf = printed page + 15
(`leaf.py --find` labels and the scan's page map read one low); extra OCR `selectlibraryofn05scha` (1917 reprint).
Against Eunomius Books 1-12 collated 2026-12-08 (brief standardization/collate/NYSSA_EUNOMIUS_LEAD_BRIEF.md); set
leaf ranges by hand (prep blew several to n149-n352).
- The untracked `standardization/collate/ocrvote.py` keeps only the last 45% of each extra OCR (`t[int(len(t)*.55):]`),
  which drops pp. 1-~320 of this volume: slice the extra OCR to the work's own pages in a private copy.
- `<h2>§N. <i>Summary</i></h2>` headings in our Title Case (case-only hunks dropped from the packets, as were
  backtick-only ones); heading words themselves were often wrong ("Exam Files", "Intake", "Uncharted").
- Lost text: Book 2 p. 105 (~150 words, 6 notes), Book 10 p. 221 (37 words). Dropped doubled "that that" in six
  Books (some shared with CCEL); a space between every note mark and the punctuation after it.
- The print sets one note number at two marks several times (ThML and ours keep two identical notes); the editors'
  Psalm references are mostly KJV numbers, some Prayer-book/LXX (Ps. xl. 20 = KJV 40:17). ThML Greek has oxia
  forms and some wrong breathings; the print misaccents genitives in -σέως.

npnf208 (Basil) — scan `niceneandpostnic08unknuoft` (1895), leaf = printed page + 86; extra OCRs
`selectlibraryofn08scha`, `selectlibraryofn0008phil_q3e0`. ThML notes have many broken Greek entities/typos, so
check them against the print. The print uses "subnumeration" (unhyphenated) in running text, ". . ." ellipses, and
"It's" for "Its". De Spiritu Sancto collated 2026-11-11 (4622138d).

anf06 (Gregory Thaumaturgus, Dionysius, Julius Africanus, …) — scan `antenicenefathte0006jame` (Buffalo 1886),
leaf = printed page + 12; extra OCRs `antenicenefather06buff`, `antenicenefather0006unse_h9i4`. Fathers2 OCR read
"Heli" as "Hell" throughout Africanus. ThML Hebrew can be in reversed logical order (check it against the image).

npnf201 (Eusebius, Church History) — scan `cu31924031002102` (Cornell, 1890), leaf = printed page + 13. The other
archive.org candidates are different volumes. The work is split into 10 Book files: run prep per Book, and fix the
leaf range by hand when a stray phrase hit widens it (Books 2 and 9). analyze's ThML range can be off by one at
book edges (the previous book's last note, or front matter such as t10 in Book 1), so check th_lo/th_hi.
- The print sets bare margin section numbers ("12", no period), and the file convention is one section per
  paragraph, "N Text". Keep ours on every "N" vs CCEL "N." hunk. A section that begins at a quotation after a
  colon or comma does start a new paragraph, at the quotation. Other mid-sentence starts are not split. The bare "1"
  is kept in single-section chapters, although the print has no numeral there. Section starts are often misplaced
  in both ours and CCEL: check them against the margin numerals.
- Chapter headings: the files use the importer's Title Case, kept for consistency (the print uses sentence-ish case).
- ThML Greek is systematically broken: `€`=ά, `ž`=ἔ, `Ž`=ᾷ, and `&amp; NNN·` (U+0387 terminator) with 139=ᾳ,
  251=ῳ, 242=ῶ, 240=ώ, 231=ό, 252=ῴ, 191=ῥ, 187=ΐ (βρεουΐον). Some notes are set in a Greek font by mistake
  ("Σεε αβόε, νοτε 5." = "See above, note 5."). Check every ThML note that carries Greek.
- Structural damage found 2026-11-11: Book 4 Chs. I–V §4 and XI–XV come from a worse retyped lineage (typos like
  "hte"; run-in sections "2At"; headings XII–XV run into the text; no notes). The notes in Books 9/10 were shifted:
  Book 9 held the Martyrs-of-Palestine notes (a duplicate of Book 8's), Book 10 held Book IX's, and Book X's were
  missing. Book 4 was then fully collated: the retyped span had also dropped words (XV §3 "dwelleth at Smyrna
  to the church of God which"; "and our Lord Jesus Christ"), and ThML note t1099 dropped a sentence (eye-skip).
- Learned across Books 2–10 (collated 2026-11-11/12 by per-Book lead agents; brief in
  standardization/collate/EUSEBIUS_LEAD_BRIEF.md):
  - fathers2 section starts are often misplaced in ours AND CCEL, frequently by one line off the margin numeral
    (26 in Book 6 alone). Check every one, and also look for run-in numerals ("And 6 when").
  - Unnumbered paragraph breaks inside a section are kept where the print has them.
  - Lost notes show up in analyze as "drift" plus unmatched defs. In Book 5 a lost note left its garbage spliced into
    the next two defs; in Book 8 a note cut off at its first Greek word did the same. The print sometimes sets two
    notes under one marker (Book 7 XXIX §1), or a note with no marker (Book 8 XI).
  - Whole notes or sentences can be missing: Book 3 lost the last six notes of XXXIX and ~120 words of the
    Papias-on-Mark note.
  - A note imported from ThML is trivially "identical to ThML", so the pipeline skips it. Proof such notes against
    the print explicitly.
  - Custom note text must use a plain "&amp;" (build re-escapes it). In notes, keep "§N" (no space) and the space
    after an opening italic abbreviation ("<i>Ibid.</i> chap.").
  - Parallel adjudicators sharing a scratchpad can overwrite each other's temp files: make them prefix their temp files.

npnf207 (Cyril of Jerusalem, Gregory Nazianzen) — scan `cu31924079626705` (Cornell 1890), leaf = printed page + 75.
No extra OCRs (the other archive.org copies 403/401). Orations 4 and 5 and the Introduction in
`Gregory of Nazianzus/Orations/` are from King's *Julian the Emperor* (1888), not fathers2 — out of scope.
24 orations collated 2026-11-13 by per-group lead agents (brief: standardization/collate/NAZIANZEN_LEAD_BRIEF.md).
- prep's leaf range is often blown wide by stray phrase hits (shared Scripture phrases; Or. 45 repeats long passages
  of Or. 38): set leaf_lo/hi by hand from the contiguous hit cluster.
- analyze's run-in detector fires on years ("a.d. 361") and on the "</blockquote>1." intro boundary — false alarms.
- Small caps → CCEL's form: "a.d." (CCEL has 135×, 0× "A.D."), "mss."/"MSS." as CCEL has it at each spot.
- The print restores æ (Cæsarius, Nicæa, Hær.) where fathers2 has "ae"; but some spots really print "ae"
  (Or. 21 "Haer. 68.7", Or. 1 "Caesarius", Or. 45 "Arimathaea"). Check the image, don't regex it.
- Defective ellipses: the print often shows 1–2 dots where type dropped out; we normalize to ". . .".
- The print sets "Introduction to …" headings and puts the oration title AFTER the editor's intro; the files keep
  title-first with the intro in <blockquote> (house layout, 117 corpus files use <blockquote>; validate allows it).
- Drift came from 1–3 lost markers or lost defs per oration (Or. 2: 205 markers off; Or. 43 note 146 held two notes
  run together); Or. 42's last note (Col. iv. 18) sat in Or. 43's ThML range.
- Errors shared by ours AND CCEL were common (same OCR lineage): "cats stones", "us His only sacrifice", "became That
  which", "bent gain", "to the fortune" (=opportune, lost at a column break), dropped repeated words ("loveth most
  most", "laughter laughter"). Read suspicious words in the print even when both agree.
- 2026-11-14, under the new typo policy: 62 print typos corrected across 21 orations (hand fixes tagged
  `"why": "print typo …"` in each merged.json). Many are wrong verse numbers in notes that were verified from the
  body text (Cant. "xi." → ii. 15, "Cor. xvii. 7" → 2 Cor. xii. 7). New Advent modernizes spelling ("today",
  "yourself"), so it is useless for hyphenation questions; CCEL is the better comparison.

npnf102 (Augustine, City of God and Christian Doctrine; Dods 1887) — scan `bwb_T3-CBR-001_2` (page image leaf =
printed page + 19, OCR text leaf + 20); extra OCRs `aselectlibrary02unknuoft`, `aselectlibraryof02unknuoft`,
`selectlibraryofn02auguuoft`. City of God Books 11-22 collated 2026-12-03 by five leads (brief
standardization/collate/CITY_OF_GOD_LEAD_BRIEF.md); Books 1-10 on 2026-12-28 by script, without adjudicators: every CCEL
hunk and every Gutenberg difference voted on by the four OCRs, then one fresh reviewer (~240k tokens), who found ~45 more.
- Project Gutenberg's transcription of Dods's 1871 edition (45304, 45305; archive.org mirrors `thecityofgodvolu45304gut`)
  differs from the print in ~40 words a Book: word-diffing ours against it, each difference voted on by the OCRs, finds
  the errors CCEL shares. It misses headings, italics, capitals, quotation marks and dashes: compare those separately.
- Books 13-15 were cut off mid-sentence (restored from ThML); analyze takes each Book's first or last note from its neighbour.
- On Christian Doctrine Books 1-4 (leaves n538-n616) collated 2026-12-04 by two leads (brief
  standardization/collate/CHRISTIAN_DOCTRINE_LEAD_BRIEF.md); the Preface had to be restored from ThML. Four lost runs of
  words are missing from CCEL too. The single-column 1873 edition (`onchristiandoctr00augu`) diffs cleanly against ours.

npnf103 (Augustine, On the Trinity) — scan `bwb_W9-DJJ-988_3` (prep's pick, 12/12), extra OCR
`aselectlibraryof03unknuoft` (the 1886 printing); leaf = printed page + 9 (prep's page_numbers map and `leaf.py
--find` labels are one too low). The 15 Book files collated 2026-12-01 by per-Book lead agents (brief:
standardization/collate/TRINITY_LEAD_BRIEF.md); prep's leaf ranges were blown wide by stray hits, set by hand.
- ThML's range overlaps at Book edges: a Book's "missing marker" for the first ThML note in range is usually the
  previous Book's last note (Books 7, 8, 12). Several identical notes ("Unum/Unus", Book 4) and repeated contexts
  (Book 1, "whom the world cannot receive") fool analyze's matcher: fix the mapping in analysis.json by hand.
- Of Holy Virginity (leaves n426-n447, collated 2026-12-03): the treatise's refrains made analyze report 90 drifted
  markers where all 195 paired with ThML in order; compare the words before each marker before believing a drift count.
  The 1886 djvu text is double-spaced (collapse spaces before searching). The 1847 Oxford edition of the same
  translations (`seventeenshorttr00augu`) settles print typos in the Moral Treatises.
- Beta-code and transliterated Greek in Shedd's "—W. G. T. S." notes and the body (ousia, eusebeia, teletai).
- Print quirks kept: Books 2 and 8 print no "1." on the Preface; Book 4 prints "22.—although" (a section starting
  mid-sentence after a heading); Book 2 printed two "26." (the second corrected to 27).
- Latin words italicized in the print's body were left plain (the files never italicized them).

npnf206 (Jerome, Letters and Select Works; Fremantle 1893) — scan `selectlibraryofn06schauoft`, leaf = printed page
+ 42; extra OCRs `selectlibraryofn06scha`, `selectlibraryof06scha`. Against Jovinianus Books 1-2 collated 2026-12-02
(brief: standardization/collate/JOVINIAN_LEAD_BRIEF.md); Book 1 starts on n388 (n386-387 end Against Helvidius).
- The fathers2 text has no em dashes at all: every print dash is a bare hyphen ("him:-\"This", "live,-that").
- Chapter numbers "N. " open paragraphs; a number glued to a note mark ("11.<sup>…</sup> Hippocrates") hides it from
  naive "N. " searches — the print has "11. ¹Hippocrates", so write "N. <sup>…</sup>Word".
- analyze can mis-map two adjacent markers, showing as "drift" plus a "missing" marker when ours are right: check
  the refmap before moving notes. Auto "split" hunks can take a wrong CCEL reading ("And so on after" = print "And
  soon after"): review them too.
- The print sometimes sets one note number on two marks sharing one note; ThML splits it into two notes.
- "R. V."/"R.V." spacing varies note by note. build.py does not turn "--" into "—" in custom note texts (hand fix).
- Against the Pelagians Books 1 and 3 collated 2026-12-07 (brief: standardization/collate/PELAGIANS_LEAD_BRIEF.md;
  Book 1 n491-509, Book 3 n513-526). The OCRs `selectlibraryof06scha` and `niceneandpostnic06unknuoft` are another
  impression with revised wording (Book 3 §17): treat their disagreements as edition differences; our scan and
  `selectlibraryofn06scha` agree. The print can drop the period after a note's book abbreviation ("Deut xviii.").
- To Pammachius Against John of Jerusalem collated 2026-12-09 (brief: standardization/collate/PAMMACHIUS_LEAD_BRIEF.md;
  n466-n489, prep's range ran n387-n491: set it by hand). Ours had "I." for section 1. The default crops can't tell a
  comma from a period: zoom the image before settling punctuation.

anf07 (Lactantius, …, the Homily ascribed to Clement, Liturgies) — scan `antenicenefather071913robe`, extra OCR
`antenicenefather0007unse_n6t3`, `antenicenefather07robeuoft`; leaf = printed page + 11 (prep's page map reads 3 low);
prep's leaf range ran ~140 leaves wide: set it from the work's first and last words. Pseudo-Clement's Second Epistle
(n528-n534) collated 2026-12-08 (one adjudicator, one reviewer); the print sets one note number twice on p. 517
(kept as two notes, as ThML has it).
- Divine Institutes Book 4 (n112-n145, pp. 101-134) collated 2026-12-09 (one lead, brief
  standardization/collate/LACTANTIUS_INSTITUTES4_LEAD_BRIEF.md; `leaf.py --find` labels read 11 low). anf07's ThML
  notes carry no italics (the print italicizes titles and terms in the notes). The extra OCRs are double-spaced and
  `ocrvote.py`'s 55% slice drops the work: slice by anchor words instead (the WD's `ocrvote_lc.py`, `notevote_lc.py`).
  Errors shared by ours and CCEL were mostly commas and shall/shalt.
- Apostolic Constitutions Books 1-8 and Canons (n402-n516) collated 2026-12-28 by script, without adjudicators: a word and punctuation vote of four
  ANF OCRs and three of ANCL 17 (1870, single column: `antenicenechrist0000unse_e3i9`, `AnteNiceneChristianLibraryV17`), which settles the ANF printer's
  own misprints and found ~130 errors CCEL shares; two readers then found ~70 more, half of them in the notes, which the vote doesn't cover.

anf08 (Twelve Patriarchs, Excerpts and Epistles, Clementina, Apocrypha, …) — scan `antenicenefather08robeuoft`, leaf = printed
page + 13 (prep's `page_numbers` read one low); no extra OCR. prep's leaf range ran two leaves wide each side: set it from the
work's first and last words. Clement's Selections from the Prophetic Scriptures (pp. 43-50, filed under Clement) collated
2026-12-08: the ThML range spills into the neighbouring works (the editor's notice before, Two Epistles Concerning
Virginity after), so the first and last hunks are "ours"; the print reuses one note number at several marks (ours
repeats the note); five commas were wrong in ours and CCEL alike (found by the reviewer, not the diff).

anf09 (Menzies' Additional Volume: Gospel of Peter … Origen on John and Matthew) — CCEL code **anf09**; prep's
detector picks anf10 (CCEL's anf10 is only the bibliography/index: "download looks wrong (too small)"): pass
`--vol anf09`. Scan `antenicenefather09robeuoft` (prep's discovery finds nothing: pass `--scan`), leaf = printed page
+ 9 (prep's `page_numbers` and `leaf.py --find` labels read 3 too LOW); extra OCRs `antenicenefather09robe`,
`antenicenefather0000alla`. Origen's Commentary on Matthew Books 1, 2, 10-14 collated 2026-12-02 by three leads
(brief: standardization/collate/ORIGEN_MATTHEW_LEAD_BRIEF.md); leaf ranges set by hand (Book 13's was blown to n127).
- `<h2>N. Title.</h2>` section headings: analyze's "numbered sections run in" lines are false alarms.
- No real drift; the "swapped" notes were notes copying the previous note's text (Book 12: 7, Book 14 n. 49), plus
  lost markers (Book 10 Ezek. xviii. 17-22; Book 13 Matt. xviii. 20, Tit. iii. 5; Book 14's last note). analyze
  mis-mapped repeated contexts ("let him die the death", Book 11): fix analysis.json by hand.
- The 2026-09 SPIonic conversion left beta-code and mis-converted Greek in the notes ("upandroj", "kosmoj",
  "συμφθνησωσιν"); ThML has only transliterations, so read the Greek off the image.
- The print sets "Or" italic and "Cf." roman in notes (ThML has them the other way round). Errors shared by ours and
  CCEL were frequent (lost words at line breaks: "came" for "became"; "faithfulness" for "faithless").
- The token diff can't see a space inside italics before a closing quote (`Him, </i>"`): grep `\s</i>"` and fix
  by hand ("hand" regex) after building.
- Origen's Commentary on John Books 1, 2, 4, 5, 6 collated 2026-12-03 (conventions:
  standardization/collate/ORIGEN_JOHN_CONVENTIONS.md). Our Book 6 was cut off mid-word in section 29 (a tail lost in the
  fathers2 import): compare a file's last section and its length with CCEL's before analyzing, since analyze only sees
  the range our text covers. A note on the NEXT book's title can land at the end of a file's range: take it out of
  analysis.json (th_hi, thml_only, missing_markers, items), or build inserts it.

## anf02 (Ante-Nicene Fathers vol. 2)
Scan `antenicenefather02robe` (1913 reprint), extra OCR `antenicenefather0002unse_j9t6`. Theophilus, To Autolycus
Book 2 collated 2026-12-02 (one adjudicator, one reviewer). config.json's page estimate is one off (leaf n107 = p. 94).
- Chapter headings lost into the running text ("…engaged. Chap. VII.-Fabulous Heathen Genealogies.") don't show as
  missing heads beyond the noise of 41 "CCEL headings not found" (ours spaced `Chapter I.-`): grep each chapter number.
- The reviewer found many errors shared by ours and CCEL ("loves" for "lovers", "spoke" for "spake", "heaven" for
  "heavens", a stray opening quote in the Sibyl's verses, a lost comma), and ligatures flattened (Cœnus, Phœnicia).
- The print itself marks one note twice (Book 2 note 7, after "holy churches" and "heresies"): ours keeps two
  identical notes (32, 33).
- Clement, Who is the Rich Man that Shall Be Saved? (n604-n617; translator line on the half-title n603) collated
  2026-12-03. analyze reported no run-in sections, yet VII and VIII ran into VI's paragraph in ours AND CCEL: read the
  print's paragraphing at every section number. The reviewer's full read found six more slips CCEL shares ("shall" for
  "shalt", a dropped "by" in "passed by by", punctuation); the print's own note "Matt. v. 9" is Matt. v. 29.
- Clement, The Instructor Books 1-3 (n222-n249, n250-n283, n284-n309; leaf = page + 13) collated 2026-12-04 (three leads, brief
  standardization/collate/CLEMENT_INSTRUCTOR_LEAD_BRIEF.md). Best witness for any Clement work: OCRs of the 1867 Edinburgh printing
  of the same translation (ANCL IV, XII: single column; `writingsofclemen01clem`), voted against the ANF's OCRs by
  `clement_wit.py` (the ANF editor revised Wilson in places: keep those). Notes that repeat a neighbour's text: 41, 257, 271 in
  Book 2, nine in Book 3 (CCEL shares some). Leads running together must use their own scratch filenames (two wrote `hand.py`).
- Clement, The Stromata Books 1, 2, 5, 6, 7 (n312-n354, n360-n392, n457-n489, n493-n533, n536-n569) collated 2026-12-04 (five leads, brief
  standardization/collate/CLEMENT_STROMATA_LEAD_BRIEF.md; Books 3, 4 and 8 not). `clement_strom_wit.py` is `clement_wit.py` with the 1867 printing's
  second volume (`writingsofclemen02clem`) for Books 2-8. The ANF editor's Elucidations follow each Book: drop their notes from `analysis.json` before
  building. Our Book 6 had lost a line that CCEL has.
- Athenagoras, A Plea for the Christians (n142-n161) collated 2026-12-10. The 1867 ANCL II printing of the same translation
  (`antenicenechrist0002unse_v8q7`, in the anf02 cache) is a third independent witness for Justin and Athenagoras: a word
  vote of it and both anf02 OCRs against the built text found a word ours and CCEL dropped ("but that that which is not").

npnf210 (Ambrose, Select Works and Letters; de Romestin 1896) — scan `selectlibraryofn10schauoft`, leaf = printed
page + 31 (prep's page map and `leaf.py --find` labels read one too low); extra OCRs `selectlibraryof189010scha`,
`nicenepostnicene10unknuoft`. Exposition of the Christian Faith Books 1-5 collated 2026-12-03 (five leads, one per
Book, each adjudicating its own packet; brief: standardization/collate/AMBROSE_FAITH_LEAD_BRIEF.md). prep blew Book
3's leaf range wide (n120-520): set it from neighbours (n273-293).
- No em dashes in fathers2; nested quotations garbled as `` `…0' ``; beta-code and transliterated Greek in body and
  notes (the print sets body Greek in italic Greek: read it off the image).
- Each chapter opens with an italic synopsis whose italics often close early (at an emphasised word or a note mark).
- The print skips §107 (Book 3) and §117 (Book 4); it numbers Book 2 §§92-93 as "93", "92" and Book 3 §87 as "67".
  It has its own typos ("cutsom", stray/unmatched quotes, misnumbered note references): many look like OCR but
  are in every scan.
- Shared ours/CCEL errors are frequent ("everlasting doom" = doors, "all/an", "be/he", lost "there", "us", "true");
  ThML drops words in notes and writes the Chi-Rho glyph as "Χρ". analyze reads adjacent marks ("²,³") as drift.
- On the Holy Spirit Books 1-3 collated 2026-12-03 (three leads, brief standardization/collate/AMBROSE_SPIRIT_LEAD_BRIEF.md;
  leaves n124-n189). Book I has no "Introduction" heading in the print (BOOK I., then the synopsis). The print's own
  numbering, kept: Book 1 skips 24, 33-39, 135-154 and prints 81, 102, 132, 182 twice; Book 2 skips 121; Book 3 prints
  14 twice, skips 40, and runs 90, 91, 92, 91, 92, 93. Two identical notes (S. Matt. xii. 32, Book 1 nn. 66-67) and
  two marks after one phrase (Book 2) make analyze report false drift: fix the refmap in analysis.json.
- The print sets quoted words italic inside the italic synopses, so ours closes the italics early and loses Latin and
  Greek italics there; notes "identical to ThML (plain text)" lose italics and dashes (the build restores ThML's).
  The scan's right edge is cut on n173 and n189 (the extra OCRs have the words). Print note slips: "Cor. v. 21",
  "[cxxviii.]", "Luke iv. 16", "Isa. xlii. 12 ff." (= xlviii), "2 Cor. ii. 14" (= 1 Cor.), "Prov. viii. 12" (= 22).
- Concerning the Mysteries (n348-n356, 9 chapters) collated 2026-12-03 without packet agents: only 11 hunks, but CCEL shares the
  lost colon in section 36 and the print's misprints (48 numbered 49, notes Ps. lxxxviii. 25 = lxxviii., 1 Cor. v. 18 = 2 Cor. iv.).
- Sermon against Auxentius (n461-n467) collated 2026-12-08 without packet agents: 34 hunks, no drift. The print sets
  §36 as "37." (37 then printed twice; corrected) and "thay" for "they"; ours and CCEL share "yon".
- On the Decease of His Brother Satyrus Books 1-2 (n192-n204, n205-n230) collated 2026-12-07 by two leads (brief
  standardization/collate/AMBROSE_SATYRUS_LEAD_BRIEF.md). The print sets §§108 and 124 of Book 2 twice (kept) and two marks side by side
  ("²³", p. 192), which analyze reports as drift. Ours and CCEL drop a doubled "that that" (seven times): the word diff
  against the djvu OCRs missed some, the reviewer's page read caught them.
- On the Duties of the Clergy Books 1-3 (n32-n74, n74-n98, n98-n120) collated 2026-12-08 by three leads (brief
  standardization/collate/AMBROSE_DUTIES_LEAD_BRIEF.md). The print sets the chapter synopses in small roman type (the files
  keep `<i>`), skips Book 1 §§190-199 and prints "200." twice, prints Book 3 §§101 and 134 twice with no 133 (all kept).
  `leaf.py`'s urllib download can time out where curl works: prefetch the leaves with curl. The `_djvu.xml` word
  coordinates give exact crops.
- Concerning Virgins Books 1-3 (n394-n404, n405-n411, n412-n418) collated 2026-12-10 by three leads (brief
  standardization/collate/AMBROSE_VIRGINS_LEAD_BRIEF.md); prep blew Book 3's leaf range wide (set n410-n420). The print
  heads Book 1's Chapter X "IX." and opens it with an unnumbered roman paragraph (kept unnumbered); Book 3 skips §36
  and prints the note "S. Mark vi. 27" with no marker (ThML's position used). `leaf.py` scales crops to 1600 px: crop
  the cached full-size JPEG to tell a comma from a period.

npnf209 (Hilary of Poitiers, John of Damascus; Watson/Pullan 1899) — scan `selectlib09oxfo` (prep's pick, 10/12), no extra
OCR; leaf = printed page + 103 for most of On the Trinity (+104 in Books 9-10: check on the image; prep's page map and
`leaf.py --find` labels read one low). Legible crops for accents: `archive.org/download/selectlib09oxfo/page/nNNN_w4000.jpg`.
On the Trinity, Books 1-12, collated 2026-12-03 by seven leads (brief standardization/collate/HILARY_TRINITY_LEAD_BRIEF.md);
prep's leaf ranges for Books 6, 8, 9, 10, 12 were blown wide by stray hits and set by hand from each Book's first words.
- The scan carries pencil and ink underlining and ticks that read as commas or dashes in the OCR, and some per-leaf OCR
  skips pencil-marked passages: read doubtful punctuation on the image.
- A space stands between every note marker and the punctuation after it (`</sup> .`): one regex hand fix per file.
- ThML italicizes "Ib." in the notes where the print sets it roman (hand fix per file); ThML notes also carry dropped
  words and wrong quote marks, so proof the "identical" notes too.
- The print numbers some notes "9a", "6a"; ThML expands "See note 9." into a duplicate of the earlier note.
- The print sets verse ranges in notes with an en/em dash ("8—16"); kept as hyphens (house form).
- Errors shared by ours and CCEL are frequent (spoke/spake, begot/begat, impossible/impassible, dropped doubled words,
  lost commas): a word diff against the scan's OCR finds them. Books 1 and 7 opened "I." (small caps); Book 9 §58 was
  "58 " with no period. Book 7 §§22-41 had been restored from CCEL in 2026 (bae60015c) and carried CCEL's errors.
- The automatic dash fix skips a dash followed by `<i>`: expect a manual list.

npnf214 (The Seven Ecumenical Councils; Percival 1900) — scan `selectlibraryof189014scha`, leaf = printed page + 41
(`leaf.py --find` labels read 5 low); extra OCRs `selectlibraryofn14scha`, `selectlibraryofn14schauoft`. Cyril's two
letters to Nestorius (n238-n239, n242-n246) collated 2026-12-03; prep's leaf range for the second was n202-n248.
- The mirror put canons and anathematisms on separate pages, and the import kept only the first: Cyril's Anathematisms
  and the canons of Nicaea, Ephesus, Constantinople 381 and the Quinisext Council were rebuilt from ThML 2026-12-04;
  so were Ancyra's and Chalcedon's canons, which had lost their last ones.

npnf212 (Leo; Gregory the Great Part I, Barmby 1895) and npnf213 (Gregory Part II, Barmby 1898). Register of
Epistles, 14 Book files, collated 2026-12-08 by 8 leads (brief standardization/collate/GREGORY_REGISTER_LEAD_BRIEF.md).
- npnf212: scan `selectlibraryof189012scha`, extra OCRs `selectlibraryofn12schauoft`, `selectlibraryofn12scha`; the
  Register (Part II pagination) has leaf = printed page + 269 (the page map and `--find` labels read one low).
  npnf213: scan `selectlibraryofn13schaff` (page map and `_djvu.xml` 500), extras `selectlibraryofn13scha`,
  `cu31924092898653`; leaf = printed page + 15. prep's leaf ranges were blown for most Books: set by hand.
  npnf213: `selectlibraryofn0013phil` is a later, CORRECTED impression: a reading it alone has may be right against four
  scans and CCEL (Ephrem: "seek out only" for "not only"), so list its lone readings and look at the page image.
- The import had stopped mid-sentence in Books 5-8 (all later letters lost) and lacked Book 12: rebuilt from ThML
  before prep. ThML-restored text carries CCEL's slips: lower-cased "Lord" for the Emperor, show/shew, lost commas.
- fathers2 headings came as "Epistle XVI to …", "Epistle XXVI, to …", a misread "XIL", a salutation set as an
  `<h2>`; Books 9-11 set the address as fragmented small-caps italics (`<i>TO </i>Januarius<i>, </i>…`): pre-decide
  the TO/OF case hunks (packet 0) and rejoin each line by hand. Greeting-line italics are often inverted.
- Barmby's notes were often truncated (Book 3's doubled when restored from ThML), but ThML has its own slips
  ("enacted"/"exacted", "secterces"): check every note in the print. The print drops many sentence-final periods.

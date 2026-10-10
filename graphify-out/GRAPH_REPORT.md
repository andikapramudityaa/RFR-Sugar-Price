# Graph Report - RFR-Sugar-Price  (2026-10-10)

## Corpus Check
- 43 files · ~115,539 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 14 file(s) not represented in the graph (top: (none) 10, .ipynb 1, .tailwind 1)

## Summary
- 5047 nodes · 20410 edges · 266 communities (158 shown, 108 thin omitted)
- Extraction: 75% EXTRACTED · 25% INFERRED · 0% AMBIGUOUS · INFERRED: 5114 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `eaacfa4c`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- plotly.min.js
- c
- Ce
- m
- Wt
- $n
- a
- be
- p
- .renderLayer
- cY
- sc
- se
- b
- Ga
- J
- mt
- d
- qe
- Da
- .apply
- t
- Ra
- .get
- Ea
- oc
- Fs
- st
- bU
- of
- gye
- le
- .push
- la
- xo
- tGt
- getImageData
- Fa
- Qi
- bl
- u
- Nl
- .indexOf
- _update
- .remove
- resize
- .fire
- package.json
- kr
- sugar/models.py
- T
- pipeline.py
- .destroy
- cs
- kN
- ut
- .slice
- .each
- l4
- ot
- X1t
- vk
- yu
- Wf
- Jc
- .replace
- M1
- ZK
- Development Setup
- e
- Vj
- .size
- oy
- E
- Vl
- If
- rfr_model/views.py
- $0
- Ca
- It
- .removeEventListener
- os
- Xu
- jhe
- .convert
- dn
- $r
- .add
- .substring
- .trim
- A6
- dut
- dg
- du
- zl
- Jv
- .populate
- ua
- us
- Tle
- oh
- .unshift
- Ss
- django_db
- sugar/views.py
- .scan_ifd
- Fye
- django_apps
- GX
- .create
- $6
- w5t
- As
- Fj
- uR
- dl
- rs
- .write
- WP
- nv
- u
- remove
- Eee
- nc
- tj
- lf
- nct
- x3
- Nn
- .loadTile
- L_t
- Bbt
- once
- setTerrain
- dXe
- dbe
- .pop
- sse
- pu
- wke
- ikt
- EHt
- Pft
- ube
- queryRenderedFeatures
- Cu
- p_t
- K9t
- Qre
- F_t
- Su
- r4t
- YK
- px
- fetchAndRenderResults
- fetchAndRenderResults
- k3
- btt
- dpt
- azt
- uke
- mo
- bs
- .put
- Qst
- processTask
- e8
- Ugt
- uM
- cW
- gp
- ti
- aJe
- Nle
- Cet
- zP
- xC
- GEMINI.md
- mGt
- kpe
- ff
- nmt
- ij
- D5e
- Vdt
- SZ
- yat
- sCt
- B3t
- BJt
- bqe
- jmt
- Eye
- cFe
- gMt
- _togglePseudoFullScreen
- kit
- zD
- gie
- XCt
- AuthAndModalTests
- build.sh
- F0t
- alt
- Are
- Bft
- Bj
- blt
- qX
- gEe
- cIe
- Cre
- Cse
- cUt
- wce
- dae
- ike
- dIe
- Dj
- dwt
- eO
- f4t
- F5e
- xZe
- fne
- fwt
- g5t
- kQt
- gje
- H9
- hq
- hse
- iD
- ldt
- M9t
- MUe
- nBe
- NU
- pie
- rrt
- rfr-sugar-price
- calculateCameraOptionsFromTo
- ste
- sYe
- oSt
- Pot
- zzt
- ygt
- Kie

## God Nodes (most connected - your core abstractions)
1. `t()` - 225 edges
2. `n()` - 205 edges
3. `i()` - 205 edges
4. `r()` - 204 edges
5. `o()` - 201 edges
6. `a()` - 168 edges
7. `u()` - 154 edges
8. `s()` - 146 edges
9. `a()` - 141 edges
10. `c()` - 130 edges

## Surprising Connections (you probably didn't know these)
- `train_on_all_datasets_task()` --uses--> `TrainingLock`  [INFERRED]
  rfr-sp-web/rfr_model/q_tasks.py → rfr-sp-web/rfr_model/models.py
- `UploadedFile` --uses--> `DatasetStorage`  [INFERRED]
  rfr-sp-web/sugar/models.py → rfr-sp-web/sugar/storage.py
- `delete_file()` --uses--> `UploadedFile`  [INFERRED]
  rfr-sp-web/sugar/views.py → rfr-sp-web/sugar/models.py
- `download_file()` --uses--> `UploadedFile`  [INFERRED]
  rfr-sp-web/sugar/views.py → rfr-sp-web/sugar/models.py
- `training_complete_hook()` --uses--> `TrainingLock`  [INFERRED]
  rfr-sp-web/rfr_model/hooks.py → rfr-sp-web/rfr_model/models.py

## Import Cycles
- None detected.

## Communities (266 total, 108 thin omitted)

### Community 0 - "plotly.min.js"
Cohesion: 0.00
Nodes (88): a9t(), A_e(), adt(), Aht(), b6e(), B6t(), bvt(), BXt() (+80 more)

### Community 1 - "c"
Cohesion: 0.03
Nodes (88): ame(), bP(), cat(), f(), cl(), tr(), clt(), Czt() (+80 more)

### Community 2 - "Ce"
Cohesion: 0.05
Nodes (74): _8e(), Fe(), ge(), Gt(), ie(), j(), Jt(), Le() (+66 more)

### Community 3 - "m"
Cohesion: 0.04
Nodes (71): $9(), A1, ac(), At(), BQ(), cm(), cn(), $ct() (+63 more)

### Community 4 - "Wt"
Cohesion: 0.05
Nodes (52): Wo(), Qi(), ai(), Apt(), Cr(), constructor(), _createCanvas(), Ws() (+44 more)

### Community 5 - "$n"
Cohesion: 0.04
Nodes (65): B7(), z(), Br(), BXe(), g(), O(), z(), d8e() (+57 more)

### Community 6 - "a"
Cohesion: 0.07
Nodes (64): a(), Ba(), Er(), fn(), $i(), ma(), nr(), Oi() (+56 more)

### Community 7 - "be"
Cohesion: 0.08
Nodes (37): dr(), bCe(), bd(), Be(), bf(), Be(), De(), et() (+29 more)

### Community 8 - "p"
Cohesion: 0.05
Nodes (89): Ast(), P(), De(), V(), v(), Dyt(), b(), k() (+81 more)

### Community 9 - ".renderLayer"
Cohesion: 0.04
Nodes (21): aD(), De(), aW(), aZ(), bc(), cc(), Co(), Dc() (+13 more)

### Community 10 - "cY"
Cohesion: 0.10
Nodes (15): AOt(), c7e(), cY(), d0(), EC(), Fw(), Kx(), MOt() (+7 more)

### Community 11 - "sc"
Cohesion: 0.04
Nodes (48): Bn(), bt(), CV(), hi, qi(), Wi(), ku(), an() (+40 more)

### Community 12 - "se"
Cohesion: 0.04
Nodes (78): ah(), _i(), An(), gr(), au(), bi(), Gn(), Ha() (+70 more)

### Community 13 - "b"
Cohesion: 0.12
Nodes (3): b(), C(), S()

### Community 14 - "Ga"
Cohesion: 0.07
Nodes (8): da(), Ga(), getLayoutProperty(), getPaintProperty(), getSource(), removeFeatureState(), setLayoutProperty(), setPaintProperty()

### Community 15 - "J"
Cohesion: 0.09
Nodes (55): Al(), de(), ft(), hr(), J(), K(), kn(), ne() (+47 more)

### Community 16 - "mt"
Cohesion: 0.06
Nodes (4): mt(), Q(), De(), yse()

### Community 17 - "d"
Cohesion: 0.06
Nodes (25): c(), M(), Nt(), d(), C(), j(), N(), re() (+17 more)

### Community 18 - "qe"
Cohesion: 0.11
Nodes (38): Bt(), ht(), io(), Di(), fi(), Ur(), Bi(), Gi() (+30 more)

### Community 20 - ".apply"
Cohesion: 0.17
Nodes (11): He(), He(), nW(), t(), o5t(), t(), Ne(), n() (+3 more)

### Community 21 - "t"
Cohesion: 0.02
Nodes (209): a_t(), aft(), Ajt(), De(), ayt(), r(), bEt(), bfe() (+201 more)

### Community 22 - "Ra"
Cohesion: 0.11
Nodes (7): _cancelRenderFrame(), Ra(), _requestRenderFrame(), setMaxPitch(), setMaxZoom(), setMinPitch(), setMinZoom()

### Community 23 - ".get"
Cohesion: 0.09
Nodes (5): kf(), Oat(), Ow(), ree(), Wt()

### Community 24 - "Ea"
Cohesion: 0.04
Nodes (29): aTe(), Ea(), al(), ba(), Rt(), D(), oa(), Qs() (+21 more)

### Community 26 - "Fs"
Cohesion: 0.10
Nodes (5): Ds(), Fs(), ko(), Or(), Qa()

### Community 27 - "st"
Cohesion: 0.10
Nodes (3): isParsed(), setMethods(), st()

### Community 29 - "of"
Cohesion: 0.06
Nodes (22): Gr(), Ji(), Ni(), pn(), ki(), li(), na(), mn() (+14 more)

### Community 30 - "gye"
Cohesion: 0.50
Nodes (4): f1t(), i(), gye(), Hye()

### Community 31 - "le"
Cohesion: 0.10
Nodes (8): kr(), le(), vi(), hn(), vi(), wr(), z(), Mn()

### Community 32 - ".push"
Cohesion: 0.06
Nodes (35): _0t(), O(), V(), $9t(), C(), aIt(), x(), cI() (+27 more)

### Community 33 - "la"
Cohesion: 0.06
Nodes (34): Ace(), brighter(), C6t(), cae(), clamp(), darker(), displayable(), E2() (+26 more)

### Community 34 - "xo"
Cohesion: 0.03
Nodes (23): aa(), Be(), et(), Cf(), Do(), Es(), Kl(), lc() (+15 more)

### Community 35 - "tGt"
Cohesion: 0.29
Nodes (7): eGt(), Igt(), r(), Pgt(), n(), rGt(), tGt()

### Community 36 - "getImageData"
Cohesion: 0.06
Nodes (37): $3e(), $3t(), addImage(), Aze(), bH(), eTe(), F3t(), G3t() (+29 more)

### Community 37 - "Fa"
Cohesion: 0.05
Nodes (5): Fa(), Fa(), finish(), ma(), mark()

### Community 39 - "bl"
Cohesion: 0.05
Nodes (13): af(), bl(), Fu(), Ic(), od(), Ni(), Pa(), ps() (+5 more)

### Community 40 - "u"
Cohesion: 0.04
Nodes (34): cIt(), flt(), u(), fQt(), u(), frt(), Gu(), hQt() (+26 more)

### Community 41 - "Nl"
Cohesion: 0.08
Nodes (5): Yi(), b6(), La(), $n(), Nl()

### Community 42 - ".indexOf"
Cohesion: 0.07
Nodes (29): _5t(), b_t(), Bnt(), Bv(), cft(), cgt(), dfe(), dlt() (+21 more)

### Community 43 - "_update"
Cohesion: 0.10
Nodes (25): addLayer(), addSource(), addSprite(), frame(), _lazyInitEmptyStyle(), moveLayer(), removeSprite(), repaint() (+17 more)

### Community 44 - ".remove"
Cohesion: 0.09
Nodes (24): addTo(), atr(), _clearWatch(), dpe(), f7t(), Fbt(), _focusFirstElement(), fpe() (+16 more)

### Community 45 - "resize"
Cohesion: 0.07
Nodes (7): dr(), xi(), ni(), resize(), setPixelRatio(), Xr(), Yt()

### Community 46 - ".fire"
Cohesion: 0.09
Nodes (8): hasImage(), isMoving(), isRotating(), isSourceLoaded(), loaded(), Lu(), _render(), setFeatureState()

### Community 47 - "package.json"
Cohesion: 0.07
Nodes (29): cross-env, postcss, postcss-cli, postcss-nested, postcss-simple-vars, rimraf, tailwindcss, @tailwindcss/postcss (+21 more)

### Community 50 - "T"
Cohesion: 0.08
Nodes (19): Z(), Re(), onRemove(), removeControl(), T(), cr(), G(), Gt() (+11 more)

### Community 52 - "pipeline.py"
Cohesion: 0.14
Nodes (8): clean_data(), forecast_future_data(), load_and_prepare_df(), merge_data(), plot_actual_vs_prediction_line(), train_model(), transform_data(), train_on_all_datasets_task()

### Community 53 - ".destroy"
Cohesion: 0.09
Nodes (11): $4(), Bn(), mn(), mQt(), wa(), zo(), K(), SO() (+3 more)

### Community 57 - "ut"
Cohesion: 0.08
Nodes (7): querySourceFeatures(), sendAsync(), ut(), He(), kt(), nt(), Ye()

### Community 58 - ".slice"
Cohesion: 0.09
Nodes (21): T(), dZ(), GPe(), sr(), K3e(), Mee(), mGe(), mRe() (+13 more)

### Community 59 - ".each"
Cohesion: 0.09
Nodes (22): b1t(), bht(), cKt(), f6e(), Foe(), G3(), gPt(), H6t() (+14 more)

### Community 60 - "l4"
Cohesion: 0.12
Nodes (17): d0e(), fgt(), gGt(), H0e(), hgt(), IUe(), j0e(), l4() (+9 more)

### Community 61 - "ot"
Cohesion: 0.14
Nodes (6): Ls(), eqt(), Ra(), ws(), ot(), To()

### Community 62 - "X1t"
Cohesion: 0.16
Nodes (12): $1t(), b(), i2(), jye(), K1t(), Pm(), Q1t(), Wye() (+4 more)

### Community 63 - "vk"
Cohesion: 0.10
Nodes (26): $2(), bOt(), d7e(), dk(), dY(), gk(), GOt(), h7e() (+18 more)

### Community 65 - "Wf"
Cohesion: 0.17
Nodes (9): Ke(), pe(), ze(), GC(), Os(), W(), Wf(), fr() (+1 more)

### Community 66 - "Jc"
Cohesion: 0.14
Nodes (10): Ant(), cne(), hMt(), hne(), Jc(), lne(), Mnt(), sne() (+2 more)

### Community 67 - ".replace"
Cohesion: 0.12
Nodes (14): Aat(), Dle(), Gue(), jot(), l5t(), l8t(), NEt(), nvt() (+6 more)

### Community 69 - "ZK"
Cohesion: 0.28
Nodes (9): dht(), Gz(), IHt(), jK(), lVe(), oHt(), RHt(), zHt() (+1 more)

### Community 70 - "Development Setup"
Cohesion: 0.14
Nodes (13): Bahasa Indonesia, Development Setup, English, Environment setup, Menjalankan Aplikasi Web, Menjalankan Background Task (Queue), Pengaturan Environment, Persiapan Pengembangan (Development Setup) (+5 more)

### Community 71 - "e"
Cohesion: 0.08
Nodes (5): _4e(), a6e(), e, pt(), T_e()

### Community 72 - "Vj"
Cohesion: 0.67
Nodes (3): p4t(), Vj(), i()

### Community 73 - ".size"
Cohesion: 0.22
Nodes (9): Bwt(), Dwe(), fB(), ghe(), llt(), Nwt(), prt(), slt() (+1 more)

### Community 75 - "E"
Cohesion: 0.08
Nodes (28): _e(), Ee(), me(), Pe(), Afe(), Ce(), oe(), DM() (+20 more)

### Community 76 - "Vl"
Cohesion: 0.16
Nodes (13): ta(), Vi(), Vl(), oa(), ft(), K(), Va(), al() (+5 more)

### Community 78 - "rfr_model/views.py"
Cohesion: 0.12
Nodes (6): training_complete_hook(), TrainingLock, plot_combined_forecast(), prediction_results_view(), start_training_view(), login_view()

### Community 79 - "$0"
Cohesion: 0.08
Nodes (33): $0(), a4e(), AEt(), b4e(), cg(), DQ(), e4e(), FQ() (+25 more)

### Community 81 - "It"
Cohesion: 0.16
Nodes (3): Ce(), It(), sr()

### Community 82 - ".removeEventListener"
Cohesion: 0.16
Nodes (4): copy(), gr(), nt(), whe()

### Community 85 - "jhe"
Cohesion: 0.20
Nodes (7): jhe(), E(), Ly(), qP(), RP(), tde(), E()

### Community 86 - ".convert"
Cohesion: 0.12
Nodes (4): _isOutOfMapMaxBounds(), project(), unproject(), _updateCircleRadius()

### Community 88 - "$r"
Cohesion: 0.10
Nodes (7): la(), di(), getFeatureState(), ji(), nr(), $r(), rr()

### Community 89 - ".add"
Cohesion: 0.05
Nodes (27): addClassName(), Bct(), l(), grt(), Hue(), Na(), oft(), oP() (+19 more)

### Community 90 - ".substring"
Cohesion: 0.13
Nodes (13): _4t(), AO(), b4t(), Dp(), dst(), GMe(), h4t(), hst() (+5 more)

### Community 91 - ".trim"
Cohesion: 0.20
Nodes (7): eTt(), mdt(), QPt(), rzt(), tTe(), tTt(), x3t()

### Community 92 - "A6"
Cohesion: 0.21
Nodes (13): A6(), Dre(), eit(), Fre(), H1(), Ire(), jrt(), Krt() (+5 more)

### Community 93 - "dut"
Cohesion: 0.07
Nodes (21): cr(), M(), dut(), er(), idt(), cr(), oe, pt() (+13 more)

### Community 95 - "du"
Cohesion: 0.09
Nodes (11): du(), Ept(), kpt(), c(), f(), kzt(), i(), OZ() (+3 more)

### Community 99 - ".populate"
Cohesion: 0.22
Nodes (4): pa(), ro(), Tn(), nm()

### Community 100 - "ua"
Cohesion: 0.18
Nodes (5): stream(), ua(), Be(), et(), Xi()

### Community 101 - "us"
Cohesion: 0.24
Nodes (4): Ta(), Tl(), us(), We()

### Community 103 - "Tle"
Cohesion: 0.31
Nodes (9): Ale(), eut(), GL(), Jlt(), Klt(), Mle(), Tle(), tut() (+1 more)

### Community 104 - "oh"
Cohesion: 0.22
Nodes (7): am(), b1(), eW(), hg(), oh, U9(), w1()

### Community 105 - ".unshift"
Cohesion: 0.25
Nodes (7): gSe(), gze(), I9t(), mze(), Sj(), Xdt(), yze()

### Community 107 - "django_db"
Cohesion: 0.18
Nodes (5): Migration, Migration, Migration, Migration, Migration

### Community 108 - "sugar/views.py"
Cohesion: 0.15
Nodes (7): get_model_paths(), prediction_table_view(), UploadedFile, dashboard_view(), delete_file(), download_file(), home()

### Community 109 - ".scan_ifd"
Cohesion: 0.50
Nodes (3): jy(), sD(), ukt()

### Community 110 - "Fye"
Cohesion: 0.22
Nodes (11): Bye(), Dye(), Fye(), I1t(), L1t(), Oye(), P1t(), qye() (+3 more)

### Community 112 - "django_apps"
Cohesion: 0.20
Nodes (3): RfrModelConfig, SugarConfig, ThemeConfig

### Community 113 - "GX"
Cohesion: 0.20
Nodes (4): drt(), GX(), jm(), vrt()

### Community 114 - ".create"
Cohesion: 0.08
Nodes (20): addControl(), _containerDimensions(), _createButton(), _createCloseButton(), fy(), getCanvasContainer(), _getClampedPixelRatio(), getContainer() (+12 more)

### Community 115 - "$6"
Cohesion: 0.67
Nodes (3): $6(), Rat(), xb()

### Community 116 - "w5t"
Cohesion: 0.20
Nodes (10): A5e(), E5e(), Gy(), M5e(), oj(), q5e(), S5e(), T5e() (+2 more)

### Community 117 - "As"
Cohesion: 0.25
Nodes (3): As(), Io(), Ss()

### Community 118 - "Fj"
Cohesion: 0.22
Nodes (9): amt(), dse(), Fj(), qSe(), umt(), vge(), vMt(), w2() (+1 more)

### Community 119 - "uR"
Cohesion: 0.29
Nodes (7): b5e(), CSt(), t5t(), uR(), w5e(), X4(), x5e()

### Community 123 - ".write"
Cohesion: 0.33
Nodes (3): jst(), Q4(), USt()

### Community 124 - "WP"
Cohesion: 0.28
Nodes (9): jVt(), KNe(), kvt(), ude(), WP(), YNe(), yvt(), ZNe() (+1 more)

### Community 126 - "u"
Cohesion: 0.09
Nodes (11): u(), Vft(), c(), d(), E(), k(), f(), h() (+3 more)

### Community 127 - "remove"
Cohesion: 0.40
Nodes (6): clearMetrics(), _diffStyle(), remove(), setStyle(), _updateDiff(), _updateStyle()

### Community 128 - "Eee"
Cohesion: 0.29
Nodes (5): Att(), Eee(), getLayer(), kee(), N4()

### Community 129 - "nc"
Cohesion: 0.29
Nodes (4): C1(), nc(), pg(), q7()

### Community 130 - "tj"
Cohesion: 0.29
Nodes (8): c5t(), I5e(), k5t(), mR(), R5e(), rj(), tj(), v2()

### Community 131 - "lf"
Cohesion: 0.15
Nodes (5): lf(), Ei(), hi(), Mr(), si()

### Community 132 - "nct"
Cohesion: 0.29
Nodes (6): fke(), gke(), jCt(), mke(), nct(), UCt()

### Community 133 - "x3"
Cohesion: 0.20
Nodes (8): Gnt(), r(), Hnt(), Nnt(), Unt(), Vnt(), Wnt(), x3()

### Community 134 - "Nn"
Cohesion: 0.25
Nodes (3): Nn(), We(), Y3()

### Community 135 - ".loadTile"
Cohesion: 0.33
Nodes (3): getImage(), loadImage(), mp()

### Community 136 - "L_t"
Cohesion: 0.33
Nodes (5): I1e(), L_t(), c(), u(), R1e()

### Community 138 - "once"
Cohesion: 0.33
Nodes (5): Bm(), off(), once(), _removeDelegatedListener(), _saveDelegatedListener()

### Community 140 - "dXe"
Cohesion: 0.48
Nodes (7): cXe(), dXe(), F5(), fXe(), hXe(), JJ(), uXe()

### Community 142 - "dbe"
Cohesion: 0.40
Nodes (4): dbe(), hbe(), oK(), yut()

### Community 143 - ".pop"
Cohesion: 0.07
Nodes (16): bhe(), pt(), Dmt(), FR(), gft(), d(), jVe(), lBe() (+8 more)

### Community 144 - "sse"
Cohesion: 0.50
Nodes (5): Est(), ilt(), pB(), sse(), vB()

### Community 146 - "wke"
Cohesion: 0.40
Nodes (6): Ake(), gW(), Tke(), WCt(), wke(), ZCt()

### Community 147 - "ikt"
Cohesion: 0.40
Nodes (6): akt(), ikt(), okt(), Pkt(), skt(), Yv()

### Community 148 - "EHt"
Cohesion: 0.29
Nodes (10): Bk(), CHt(), EHt(), fve(), HK(), kHt(), LHt(), qHt() (+2 more)

### Community 149 - "Pft"
Cohesion: 0.33
Nodes (6): bZ(), jRe(), Pft(), TZ(), WRe(), yFt()

### Community 150 - "ube"
Cohesion: 0.33
Nodes (5): cbe(), Ebt(), Mbt(), P4(), ube()

### Community 151 - "queryRenderedFeatures"
Cohesion: 0.33
Nodes (5): _createDelegatedListener(), eGe(), Pjt(), queryRenderedFeatures(), xxt()

### Community 153 - "p_t"
Cohesion: 0.33
Nodes (5): D$t(), H5(), p_t(), i(), r$t()

### Community 154 - "K9t"
Cohesion: 0.67
Nodes (4): Dze(), iY(), K9t(), nY()

### Community 155 - "Qre"
Cohesion: 0.40
Nodes (6): eie(), git(), mit(), pit(), Qre(), UPe()

### Community 156 - "F_t"
Cohesion: 0.40
Nodes (6): F_t(), j5(), q1e(), RJe(), W5(), z$t()

### Community 158 - "r4t"
Cohesion: 0.50
Nodes (4): a4t(), i4t(), n4t(), r4t()

### Community 159 - "YK"
Cohesion: 0.40
Nodes (5): KK(), NHt(), oVe(), vht(), YK()

### Community 161 - "fetchAndRenderResults"
Cohesion: 0.47
Nodes (3): fetchAndRenderResults(), fetchAndRenderTable(), switchTab()

### Community 162 - "fetchAndRenderResults"
Cohesion: 0.60
Nodes (3): fetchAndRenderResults(), fetchAndRenderTable(), switchTab()

### Community 163 - "k3"
Cohesion: 0.67
Nodes (3): Ab(), k3(), Noe()

### Community 164 - "btt"
Cohesion: 0.40
Nodes (4): Aee(), btt(), p6(), Tee()

### Community 165 - "dpt"
Cohesion: 0.50
Nodes (5): ave(), dpt(), ive(), nve(), rve()

### Community 166 - "azt"
Cohesion: 0.50
Nodes (3): azt(), s(), hDe()

### Community 167 - "uke"
Cohesion: 0.60
Nodes (5): bke(), cke(), uke(), xke(), yke()

### Community 170 - ".put"
Cohesion: 0.33
Nodes (6): Bve(), jpt(), mpt(), qve(), Spt(), wpt()

### Community 171 - "Qst"
Cohesion: 0.50
Nodes (4): bMt(), FSt(), mj(), Qst()

### Community 172 - "processTask"
Cohesion: 0.50
Nodes (4): completeTask(), process(), processTask(), receive()

### Community 173 - "e8"
Cohesion: 0.67
Nodes (3): e8(), h_e(), K_t()

### Community 174 - "Ugt"
Cohesion: 0.40
Nodes (3): FK(), Ugt(), Z0e()

### Community 178 - "ti"
Cohesion: 0.16
Nodes (3): Lr(), Ile(), ti()

### Community 179 - "aJe"
Cohesion: 0.50
Nodes (4): aJe(), d(), h$t(), nJe()

### Community 180 - "Nle"
Cohesion: 0.50
Nodes (4): Ble(), cue(), gut(), Nle()

### Community 181 - "Cet"
Cohesion: 0.67
Nodes (4): Cet(), Iet(), Let(), Xw()

### Community 182 - "zP"
Cohesion: 0.33
Nodes (6): Ddt(), FP(), hhe(), Khe(), zP(), a()

### Community 186 - "kpe"
Cohesion: 0.50
Nodes (4): Epe(), kpe(), L0t(), P0t()

### Community 188 - "ff"
Cohesion: 0.50
Nodes (4): ff(), P1(), v0(), zv()

### Community 189 - "nmt"
Cohesion: 0.40
Nodes (5): cmt(), hge(), nmt(), omt(), smt()

### Community 190 - "ij"
Cohesion: 0.50
Nodes (4): ij(), K4(), pR(), Y4()

### Community 192 - "Vdt"
Cohesion: 0.50
Nodes (4): Nhe(), qhe(), Udt(), Vdt()

### Community 196 - "sCt"
Cohesion: 0.67
Nodes (3): aCt(), oCt(), sCt()

### Community 197 - "B3t"
Cohesion: 0.67
Nodes (3): B3t(), N3t(), q3t()

### Community 198 - "BJt"
Cohesion: 0.67
Nodes (3): BJt(), LKe(), NJt()

### Community 199 - "bqe"
Cohesion: 0.67
Nodes (3): bqe(), f(), s()

### Community 200 - "jmt"
Cohesion: 0.67
Nodes (3): BSe(), jmt(), a()

### Community 202 - "cFe"
Cohesion: 0.67
Nodes (3): cFe(), E7t(), k7t()

### Community 203 - "gMt"
Cohesion: 0.67
Nodes (3): ej(), f5t(), gMt()

### Community 204 - "_togglePseudoFullScreen"
Cohesion: 0.67
Nodes (3): _exitFullscreen(), _requestFullscreen(), _togglePseudoFullScreen()

### Community 205 - "kit"
Cohesion: 0.67
Nodes (3): f3(), kit(), uie()

### Community 206 - "zD"
Cohesion: 0.67
Nodes (3): F6t(), z6t(), zD()

### Community 207 - "gie"
Cohesion: 0.67
Nodes (3): gie(), jO(), Vit()

## Knowledge Gaps
- **9 isolated node(s):** `rfr-sugar-price`, `@tailwindcss/postcss`, `cross-env`, `postcss`, `postcss-cli` (+4 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1266 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **108 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `bo()` connect `se` to `plotly.min.js`, `.push`, `xo`, `m`, `Wt`, `.slice`, `.getTileByID`, `bl`, `mo`, `be`, `setTerrain`, `J`, `mt`, `d`, `cs`, `Fs`?**
  _High betweenness centrality (0.016) - this node is a cross-community bridge._
- **Are the 177 inferred relationships involving `t()` (e.g. with `a()` and `AEt()`) actually correct?**
  _`t()` has 177 INFERRED edges - model-reasoned connections that need verification._
- **What connects `rfr-sugar-price`, `@tailwindcss/postcss`, `cross-env` to the rest of the system?**
  _9 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `plotly.min.js` be split into smaller, more focused modules?**
  _Cohesion score 0.004878048780487805 - nodes in this community are weakly interconnected._
- **Why does `Ve()` connect `J` to `plotly.min.js`, `be`, `E`, `resize`, `qe`, `.get`, `le`?**
  _High betweenness centrality (0.015) - this node is a cross-community bridge._
- **Are the 106 inferred relationships involving `n()` (e.g. with `st()` and `a_t()`) actually correct?**
  _`n()` has 106 INFERRED edges - model-reasoned connections that need verification._
- **Should `c` be split into smaller, more focused modules?**
  _Cohesion score 0.02923538230884558 - nodes in this community are weakly interconnected._
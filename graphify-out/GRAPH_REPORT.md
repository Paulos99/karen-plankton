# Graph Report - workspace  (2026-11-29)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 193 nodes · 410 edges · 19 communities (17 shown, 2 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 16 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `489ccd2d`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17

## God Nodes (most connected - your core abstractions)
1. `sayLine()` - 21 edges
2. `setState()` - 20 edges
3. `handleText()` - 18 edges
4. `listen()` - 18 edges
5. `make()` - 16 edges
6. `stop()` - 14 edges
7. `photoFlow()` - 12 edges
8. `newTurn()` - 11 edges
9. `playBuf()` - 10 edges
10. `turnLLM()` - 10 edges

## Surprising Connections (you probably didn't know these)
- `stop()` --indirect_call--> `ensureWake()`  [INFERRED]
  app.js → app.js  _Bridges community 10 → community 9_
- `loadAsr()` --indirect_call--> `ensureWake()`  [INFERRED]
  app.js → app.js  _Bridges community 11 → community 9_
- `handleText()` --calls--> `photoFlow()`  [EXTRACTED]
  app.js → app.js  _Bridges community 10 → community 5_
- `photoFlow()` --calls--> `clip()`  [EXTRACTED]
  app.js → app.js  _Bridges community 10 → community 13_
- `photoFlow()` --calls--> `playBuf()`  [EXTRACTED]
  app.js → app.js  _Bridges community 10 → community 7_

## Import Cycles
- None detected.

## Communities (19 total, 2 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.12
Nodes (11): items(), w(), speed(), synth(), tts_text(), worker(), walk(), line_from() (+3 more)

### Community 1 - "Community 1"
Cohesion: 0.16
Nodes (21): bodyBuf(), chat(), clamp(), crypto, fetchT(), globalHits, handler(), hdrs() (+13 more)

### Community 2 - "Community 2"
Cohesion: 0.24
Nodes (14): make(), at(), bg(), drawGreet(), drawLove(), drawPose(), face(), fillGlow() (+6 more)

### Community 3 - "Community 3"
Cohesion: 0.22
Nodes (9): branch(), hasName(), intent(), line(), parse(), phraseHit(), pick(), sys() (+1 more)

### Community 4 - "Community 4"
Cohesion: 0.21
Nodes (7): micFlow(), micTarget(), setMicIdx(), setVolume(), showVol(), volTarget(), volumeFlow()

### Community 5 - "Community 5"
Cohesion: 0.32
Nodes (12): backend(), grammar(), handleText(), listen(), loveOff(), loveOn(), newTurn(), newWakeRec() (+4 more)

### Community 6 - "Community 6"
Cohesion: 0.20
Nodes (3): words(), i32(), s()

### Community 7 - "Community 7"
Cohesion: 0.31
Nodes (10): clearMood(), fakeVoice(), markLatency(), playBlob(), playBuf(), rms(), sayLine(), showSubs() (+2 more)

### Community 8 - "Community 8"
Cohesion: 0.25
Nodes (3): chat(), Cloud(), validate()

### Community 9 - "Community 9"
Cohesion: 0.39
Nodes (8): ac(), ensureWake(), keepAwake(), micTap(), openMic(), renderWake(), startRecord(), stopWake()

### Community 10 - "Community 10"
Cohesion: 0.36
Nodes (8): closeCam(), closeMic(), drawFrame(), fx(), photoFlow(), stop(), stopAudio(), svgFile()

### Community 11 - "Community 11"
Cohesion: 0.38
Nodes (7): draw(), fetchModel(), loadAsr(), openMenu(), renderAsr(), startModel(), state()

### Community 12 - "Community 12"
Cohesion: 0.40
Nodes (3): L(), mk(), walk()

### Community 13 - "Community 13"
Cohesion: 0.40
Nodes (5): clip(), endPose(), nextPose(), posingFlow(), warmDecode()

### Community 14 - "Community 14"
Cohesion: 0.40
Nodes (5): greetFlow(), mood(), setMood(), setState(), showFace()

### Community 15 - "Community 15"
Cohesion: 0.40
Nodes (4): main, name, private, version

### Community 16 - "Community 16"
Cohesion: 0.50
Nodes (4): danceTick(), resumeDance(), setBeatVisual(), startDance()

## Knowledge Gaps
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `listen()` connect `Community 5` to `Community 4`, `Community 7`, `Community 9`, `Community 10`, `Community 11`, `Community 13`, `Community 14`?**
  _High betweenness centrality (0.003) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `setState()` (e.g. with `app.js` and `mood()`) actually correct?**
  _`setState()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.12183908045977011 - nodes in this community are weakly interconnected._
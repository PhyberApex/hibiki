# Changelog

## [1.9.1](https://github.com/PhyberApex/hibiki/compare/v1.9.0...v1.9.1) (2026-12-05)


### Bug Fixes

* **deps:** update dependency music-metadata to v13 ([#864](https://github.com/PhyberApex/hibiki/issues/864)) ([d945b5c](https://github.com/PhyberApex/hibiki/commit/d945b5c41bd5bfa86cecf970bf1df370e5ba7d04))

## [1.9.0](https://github.com/PhyberApex/hibiki/compare/v1.8.0...v1.9.0) (2026-11-26)


### Features

* **scenes:** overlap the Music Mode advance with the outgoing track ([#739](https://github.com/PhyberApex/hibiki/issues/739)) ([4cefd56](https://github.com/PhyberApex/hibiki/commit/4cefd56c52278989b640f120b9924efc4bc33fce))


### Bug Fixes

* **audio:** bound audio IPC chunks, stream registries, Browser tab count and ambience repeat gap ([#806](https://github.com/PhyberApex/hibiki/issues/806)) ([e623bdd](https://github.com/PhyberApex/hibiki/commit/e623bdd52fdea3eb6da2fa820bf59645671263c7))
* **audio:** bound file-declared sample rate, channels and chunk sizes in decoders ([#787](https://github.com/PhyberApex/hibiki/issues/787)) ([1fb4d6c](https://github.com/PhyberApex/hibiki/commit/1fb4d6c9e9869ebc24e5927af1d134cb53c10d49))
* **browser:** stop nesting controls inside buttons in the tab bar and bookmark lists ([#734](https://github.com/PhyberApex/hibiki/issues/734)) ([40146c6](https://github.com/PhyberApex/hibiki/commit/40146c6770dadc298f7d4677db6d5627de27fbdd))
* **deps:** override ws to ^8.21.1 so the Discord voice gateway loads a patched copy ([#800](https://github.com/PhyberApex/hibiki/issues/800)) ([fd0aea0](https://github.com/PhyberApex/hibiki/commit/fd0aea0768ee3d82c3697146aaa42b6965d1e35e))
* **deps:** update dependency @snazzah/davey to ^0.2.0 ([#747](https://github.com/PhyberApex/hibiki/issues/747)) ([fe93da4](https://github.com/PhyberApex/hibiki/commit/fe93da41122fa2321c46870d96abe65d4a4faa3d))
* **effects:** bound Effect PCM cache decodes and cancel ones nobody will play ([#796](https://github.com/PhyberApex/hibiki/issues/796)) ([e364ef6](https://github.com/PhyberApex/hibiki/commit/e364ef6db16884363fdb183dcd36fd71412ea439))
* **packaging:** flip Electron Fuses to disable runAsNode, NODE_OPTIONS and --inspect in packaged builds ([#793](https://github.com/PhyberApex/hibiki/issues/793)) ([1fedb30](https://github.com/PhyberApex/hibiki/commit/1fedb309b51688a902dab47a5a4cad0b154d1f99)), closes [#770](https://github.com/PhyberApex/hibiki/issues/770)
* **packaging:** ship an allowlist in app.asar so a local .env never packages ([#786](https://github.com/PhyberApex/hibiki/issues/786)) ([61ba0c1](https://github.com/PhyberApex/hibiki/commit/61ba0c11dc022c59886c5eb3d3c981d575a9b415))
* **registry:** validate entries with ajv and stop running PR-authored scripts with a write token ([#801](https://github.com/PhyberApex/hibiki/issues/801)) ([04784bb](https://github.com/PhyberApex/hibiki/commit/04784bb518604f77b4057874da45ea86fa388231))
* **scenes:** cap Scene import entries, items, archive size and compression ratio ([#791](https://github.com/PhyberApex/hibiki/issues/791)) ([bb3e9c0](https://github.com/PhyberApex/hibiki/commit/bb3e9c02e2373fddc624061662148651c5f6f64f))
* **security:** add a CSP to hibiki://app, a preload channel allowlist and IPC sender checks ([#797](https://github.com/PhyberApex/hibiki/issues/797)) ([91fc15c](https://github.com/PhyberApex/hibiki/commit/91fc15cb42ff8d0500f86192c59d3877b0600643))
* **security:** escape control characters in hibiki.log lines and redact secrets from the Diagnostics log tail ([#803](https://github.com/PhyberApex/hibiki/issues/803)) ([f7fad27](https://github.com/PhyberApex/hibiki/commit/f7fad27d6925af5f522e37ecbf22cb1ceffb37c9))
* **security:** harden devtools, favicons, dialog text, imported filenames, Vision caps, sound-URL origin and DAVE state ([#808](https://github.com/PhyberApex/hibiki/issues/808)) ([7ba5f8e](https://github.com/PhyberApex/hibiki/commit/7ba5f8e53ae1d30e7d040687e95d6cf78e190670))
* **security:** harden the hibiki:// handler, Ogg codec sniffing and the Scene Registry gate ([#807](https://github.com/PhyberApex/hibiki/issues/807)) ([959906f](https://github.com/PhyberApex/hibiki/commit/959906f36a8363b555428ba7afb77267469ced9e))
* **security:** keep Browser tabs on web pages and refuse downloads ([#798](https://github.com/PhyberApex/hibiki/issues/798)) ([e6fb507](https://github.com/PhyberApex/hibiki/commit/e6fb5070f0a3e4a93a283ce79245f4cbecc4e8ab))
* **security:** pin the Claude provider to api.anthropic.com and stop reading .env from cwd ([#799](https://github.com/PhyberApex/hibiki/issues/799)) ([3fef7a3](https://github.com/PhyberApex/hibiki/commit/3fef7a3759f94f6818ea283e4934e2a34433d758))
* **sound:** refuse symlinked sounds so a file cannot be read or streamed from outside the library ([#788](https://github.com/PhyberApex/hibiki/issues/788)) ([a7b6a9f](https://github.com/PhyberApex/hibiki/commit/a7b6a9ffde36b06c7a3c6e9450362010b95e5218))
* **storage:** write app-config.json and its backups owner-only and redact secrets from corrupt backups ([#792](https://github.com/PhyberApex/hibiki/issues/792)) ([5241754](https://github.com/PhyberApex/hibiki/commit/5241754d79538c717801409e70db4f8fe6bc1baf))
* **views:** revert failed Vision Provider select, stop preview before delete, warn on bare typing-key Hotkeys, end endless Connecting banner ([#732](https://github.com/PhyberApex/hibiki/issues/732)) ([0d7d82b](https://github.com/PhyberApex/hibiki/commit/0d7d82b7b64de487886d15491285c048c14c73b9)), closes [#716](https://github.com/PhyberApex/hibiki/issues/716)
* **vision:** guard the OpenAI-compatible Base URL and bind the API key to its endpoint ([#790](https://github.com/PhyberApex/hibiki/issues/790)) ([a6eed30](https://github.com/PhyberApex/hibiki/commit/a6eed307b42d14f0e1ec727229cdf268468990e5))

## [1.8.0](https://github.com/PhyberApex/hibiki/compare/v1.7.0...v1.8.0) (2026-10-30)


### Features

* **diagnostics:** copy a redacted diagnostics summary from Settings ([#718](https://github.com/PhyberApex/hibiki/issues/718)) ([ffff995](https://github.com/PhyberApex/hibiki/commit/ffff995cccb23fc18bca363fa0c74360dcce5572))
* **effects:** pre-warm the Effect PCM cache when a Scene opens or becomes the Playing Scene ([#703](https://github.com/PhyberApex/hibiki/issues/703)) ([890891a](https://github.com/PhyberApex/hibiki/commit/890891ab5d9e5a235946c5a3a46f9e55ef0c22ed))
* **music:** read each Music track's duration and show an elapsed / total timer ([#702](https://github.com/PhyberApex/hibiki/issues/702)) ([8fd9617](https://github.com/PhyberApex/hibiki/commit/8fd9617fc4e35b9c0de385355d6aa737aefeb22c))
* **scenes:** reorder Scenes by drag or keyboard so Previous/Next Scene follow the GM's order ([#704](https://github.com/PhyberApex/hibiki/issues/704)) ([922023b](https://github.com/PhyberApex/hibiki/commit/922023bda4c9efa48faf58bb1ec4afd6e05891b2))


### Bug Fixes

* **a11y:** ignore key auto-repeat in HotkeyRecorder, close Registry and Resolve dialogs on Escape ([#688](https://github.com/PhyberApex/hibiki/issues/688)) ([d47fde6](https://github.com/PhyberApex/hibiki/commit/d47fde652aff42d43b19926bd2d530cdd9db6a8d))
* **audio:** destroy a voice connection that never becomes ready instead of reporting it joined ([#674](https://github.com/PhyberApex/hibiki/issues/674)) ([f657786](https://github.com/PhyberApex/hibiki/commit/f657786d1e48922e0ed832ba5d12d7cc4a057b9a))
* **audio:** destroy the AudioEngine when a manager leaves or loses its voice connection ([#672](https://github.com/PhyberApex/hibiki/issues/672)) ([73f1497](https://github.com/PhyberApex/hibiki/commit/73f149765bf2857db4bb65d5d37dd2fcbca279be))
* **audio:** drop plays that land on a torn-down Target and stop attenuating renderer-fallback streams twice ([#726](https://github.com/PhyberApex/hibiki/issues/726)) ([edb3e97](https://github.com/PhyberApex/hibiki/commit/edb3e9735f5f41eb2ca97753906db1e1293b0172))
* **audio:** guard non-finite ramp inputs, byte-budget the Effect PCM cache, read WAV data size 0 to EOF ([#694](https://github.com/PhyberApex/hibiki/issues/694)) ([1375a2c](https://github.com/PhyberApex/hibiki/commit/1375a2ca23eed7a4617b9cb31dcc32000c70cfb1))
* **audio:** keep the live Music volume across a loop restart ([#671](https://github.com/PhyberApex/hibiki/issues/671)) ([e39c3fb](https://github.com/PhyberApex/hibiki/commit/e39c3fb1a45ccf718fb1cab4c62787bf04e01448))
* **audio:** release the decoder and file handle when a PCM stream is destroyed ([#670](https://github.com/PhyberApex/hibiki/issues/670)) ([ae2192a](https://github.com/PhyberApex/hibiki/commit/ae2192a657000e10d89c3b5f8ff4516f970fbeeb))
* **audio:** route a captured &lt;audio&gt; element to the Output Device under the Local Target ([#680](https://github.com/PhyberApex/hibiki/issues/680)) ([e7d78b7](https://github.com/PhyberApex/hibiki/commit/e7d78b7fc044ed2aab9f9acf920b82ad220a3c80))
* **audio:** stop a looping track whose source errors instead of re-decoding it ([#673](https://github.com/PhyberApex/hibiki/issues/673)) ([830f662](https://github.com/PhyberApex/hibiki/commit/830f662a8e712815cf9c674501be7d0628b7e598))
* **audio:** stop bulk stops from resurrecting a loop restart mid-decode ([#669](https://github.com/PhyberApex/hibiki/issues/669)) ([444b268](https://github.com/PhyberApex/hibiki/commit/444b26845310c0ffbee3173898960d06b2ba193a))
* **browser:** keep a background-created tab hidden, allow un-routing while the Target cannot play, keep typed URLs ([#684](https://github.com/PhyberApex/hibiki/issues/684)) ([f192a96](https://github.com/PhyberApex/hibiki/commit/f192a9606ce2ee4ca5d11d38a92fb3537fa825f8))
* **discord:** destroy a client whose login is still in flight on reconnect, logout and shutdown ([#681](https://github.com/PhyberApex/hibiki/issues/681)) ([8469017](https://github.com/PhyberApex/hibiki/commit/84690174f16a6331a95c8ea925acf5b4602ef471))
* **electron:** exit 1 on fatal startup, non-blocking uncaught error dialog, details-object navigation, log silent branches ([#690](https://github.com/PhyberApex/hibiki/issues/690)) ([e38d594](https://github.com/PhyberApex/hibiki/commit/e38d594633bb1d491bf693850306b3ef0ae13d0e))
* **electron:** tear down chunked-IPC audio streams and Browser tabs when the renderer crashes or reloads ([#683](https://github.com/PhyberApex/hibiki/issues/683)) ([185ad22](https://github.com/PhyberApex/hibiki/commit/185ad221957fd838223ae5d67c6e9be0f608bfce))
* **hotkeys:** keep later Hotkeys responsive when a Scene start hangs on an unplayable element ([#730](https://github.com/PhyberApex/hibiki/issues/730)) ([b79b793](https://github.com/PhyberApex/hibiki/commit/b79b793bfe451cdacdbd2d082293188202b27f78))
* **main:** deny Browser tab pages every permission and all screen capture ([#721](https://github.com/PhyberApex/hibiki/issues/721)) ([55b8b1d](https://github.com/PhyberApex/hibiki/commit/55b8b1d3f9647adeece9dfacb83596d333d017ad))
* **main:** keep streams and Browser tabs when the guard blocks a main-window navigation ([#722](https://github.com/PhyberApex/hibiki/issues/722)) ([70cd88f](https://github.com/PhyberApex/hibiki/commit/70cd88f57d63898a4e6e29373b4ceac404a1a95a))
* **media:** stop the Sound Library preview when its panel is left or a Scene starts ([#686](https://github.com/PhyberApex/hibiki/issues/686)) ([2b1488c](https://github.com/PhyberApex/hibiki/commit/2b1488c5498f02e53678d91b3570e62fe878737f))
* **persistence:** fsync atomic JSON writes and let a concurrent set win over the plaintext-secret migration ([#691](https://github.com/PhyberApex/hibiki/issues/691)) ([8743ea6](https://github.com/PhyberApex/hibiki/commit/8743ea65be74abc46104849e32c30cd01a002076))
* **protocol:** clamp Range ends, answer bad ranges with 416, never stream a directory for hibiki://app ([#689](https://github.com/PhyberApex/hibiki/issues/689)) ([a7045e1](https://github.com/PhyberApex/hibiki/commit/a7045e1217535358311be425dd63238b4aeeeb57))
* **registry:** serve the stale cached index when the index fetch fails ([#724](https://github.com/PhyberApex/hibiki/issues/724)) ([861b1e5](https://github.com/PhyberApex/hibiki/commit/861b1e59750169aa267eeee58faacea7bf7f6da1))
* **renderer-audio:** stop tab tracks when routed capture setup fails and drop stale waitForPlayable listeners ([#693](https://github.com/PhyberApex/hibiki/issues/693)) ([4dfc4fa](https://github.com/PhyberApex/hibiki/commit/4dfc4faf10f65f7ea3b543950862bdc6f98461ca))
* **scene-playback:** abort a superseded Scene start-up instead of starting its remaining Ambience and Music ([#675](https://github.com/PhyberApex/hibiki/issues/675)) ([b1bbeea](https://github.com/PhyberApex/hibiki/commit/b1bbeea9444b311eac6becc313eb5d2616ad72bd))
* **scene-playback:** apply master volume to the Playing Scene's items, not the open Scene's ([#677](https://github.com/PhyberApex/hibiki/issues/677)) ([38961cc](https://github.com/PhyberApex/hibiki/commit/38961cc6dafad1681f49931deded00306c184000))
* **scene-playback:** bring back a renderer-fallback Ambience still fading out when a Scene Crossfade wants it ([#679](https://github.com/PhyberApex/hibiki/issues/679)) ([4bd464d](https://github.com/PhyberApex/hibiki/commit/4bd464d243cdaaac9563a1aaa9ba321f49666e87))
* **scene-playback:** drop an Ambience or Effect start overtaken by a Stop during its start-up ([#676](https://github.com/PhyberApex/hibiki/issues/676)) ([a5eacbc](https://github.com/PhyberApex/hibiki/commit/a5eacbc4eae8cd60c761ee5b66020e5a5a78124a))
* **scenes:** guard New scene against double submit, stop removed playing tracks, surface load and save failures ([#685](https://github.com/PhyberApex/hibiki/issues/685)) ([33502fb](https://github.com/PhyberApex/hibiki/commit/33502fb422b67d839bccb959d86042149f10d9ae))
* **scenes:** import and export Scenes without blocking the main process ([#725](https://github.com/PhyberApex/hibiki/issues/725)) ([cf6bdf5](https://github.com/PhyberApex/hibiki/commit/cf6bdf5223a0810861e951b720a8499bc1bddccc))
* **scenes:** keep a different Playing Scene when deleting the open Scene and refuse duplicate relinks ([#731](https://github.com/PhyberApex/hibiki/issues/731)) ([1ec2c09](https://github.com/PhyberApex/hibiki/commit/1ec2c0993391f5762d77cc820b458f506d56e1aa))
* **scenes:** keep the Ambience repeat interval through export and import ([#723](https://github.com/PhyberApex/hibiki/issues/723)) ([a8d0cf0](https://github.com/PhyberApex/hibiki/commit/a8d0cf068ec85f1d8a0e15010d5d01e226c516ce))
* **scenes:** release errored fallback Music's stream and log play calls a Target cannot take ([#729](https://github.com/PhyberApex/hibiki/issues/729)) ([66c57dd](https://github.com/PhyberApex/hibiki/commit/66c57dd9109b04830acdfb8803845755b48bfddc))
* **scenes:** stop a loading fallback Ambience and keep Music bookkeeping on quick Scene Crossfades ([#728](https://github.com/PhyberApex/hibiki/issues/728)) ([b822e05](https://github.com/PhyberApex/hibiki/commit/b822e054b72864712a2ca12877c28621a24bd62e))
* **scenes:** validate imported Scenes, bound bundled-sound extraction and never overwrite library files ([#682](https://github.com/PhyberApex/hibiki/issues/682)) ([d23b7d3](https://github.com/PhyberApex/hibiki/commit/d23b7d37b2dafb5a4732cba9b8d1f784dbe752fd))
* **security:** encrypt the OpenAI-compatible Vision key and stop logging config values ([#668](https://github.com/PhyberApex/hibiki/issues/668)) ([97f8578](https://github.com/PhyberApex/hibiki/commit/97f857811041f3a6697c070b5e4b4bc5e899d44e))
* **security:** keep the main window on the app and open its links in the system browser ([#667](https://github.com/PhyberApex/hibiki/issues/667)) ([bc8acd2](https://github.com/PhyberApex/hibiki/commit/bc8acd2f01a361d2d444863645b551519f996a5f))
* **settings:** revert controls on failed saves, surface Connect failures, refresh Settings and Media under KeepAlive ([#687](https://github.com/PhyberApex/hibiki/issues/687)) ([5b16f3b](https://github.com/PhyberApex/hibiki/commit/5b16f3b7d04951bc390b1958ba232c213468637a))
* **sounds:** derive sound ids by stripping only the trailing extension ([#692](https://github.com/PhyberApex/hibiki/issues/692)) ([331027b](https://github.com/PhyberApex/hibiki/commit/331027b62d6ab14521a082022eb21cc372ae42e0))
* **sounds:** keep Sound ids inside the library directory ([#665](https://github.com/PhyberApex/hibiki/issues/665)) ([af7c1bf](https://github.com/PhyberApex/hibiki/commit/af7c1bf706ebd21632dfdd51d885efe9d081f9d2))

## [1.7.0](https://github.com/PhyberApex/hibiki/compare/v1.6.0...v1.7.0) (2026-10-28)


### Features

* **browser:** Routed Tabs follow the master volume and get a Tab Volume ([#540](https://github.com/PhyberApex/hibiki/issues/540)) ([#583](https://github.com/PhyberApex/hibiki/issues/583)) ([edc86d3](https://github.com/PhyberApex/hibiki/commit/edc86d30b10a6eaaf3ebc468102f9a746d487592))
* **hotkeys:** add Action Hotkeys for Stop all Effects, master volume and previous/next Scene ([#553](https://github.com/PhyberApex/hibiki/issues/553)) ([3778d87](https://github.com/PhyberApex/hibiki/commit/3778d87b9a968e2c7c46bca0ca146b0b83269901))
* **local:** pick an Output Device for the Local Target ([#549](https://github.com/PhyberApex/hibiki/issues/549)) ([4a4584e](https://github.com/PhyberApex/hibiki/commit/4a4584e56b6d5de24f0a5be7d25ff408c6b3ec23))
* opt-in Usage Stats, off by default (ADR-0008) ([#604](https://github.com/PhyberApex/hibiki/issues/604)) ([473fd27](https://github.com/PhyberApex/hibiki/commit/473fd27ebc43b7603809df3cd05255c5895daf86))
* **scenes:** add Music Mode (single, sequential, shuffle) with renderer-driven advance ([#563](https://github.com/PhyberApex/hibiki/issues/563)) ([fe574d5](https://github.com/PhyberApex/hibiki/commit/fe574d51b2071e9e8b5ba140bb8f3ea55cb915e9))
* **settings:** a Remove action clears the Discord token ([#597](https://github.com/PhyberApex/hibiki/issues/597)) ([0847b08](https://github.com/PhyberApex/hibiki/commit/0847b083746f13f102ade127ecb7875d9e0c1496))
* show an update notice on launch when a newer release exists ([#587](https://github.com/PhyberApex/hibiki/issues/587)) ([3a0ebf7](https://github.com/PhyberApex/hibiki/commit/3a0ebf74c45911010b7386eb772b8a7a33d179ab))


### Bug Fixes

* **audio:** send unsupported WAV variants to the renderer fallback; close backend branch gaps ([#614](https://github.com/PhyberApex/hibiki/issues/614)) ([5b038bf](https://github.com/PhyberApex/hibiki/commit/5b038bf05a2a4ead210c06b411c00f7961b448b5))
* **deps:** update dependency @anthropic-ai/sdk to ^0.135.0 ([#556](https://github.com/PhyberApex/hibiki/issues/556)) ([04e116a](https://github.com/PhyberApex/hibiki/commit/04e116a9669e3c0cc0b4c603adf4964ffc647041))
* **deps:** update dependency @anthropic-ai/sdk to ^0.137.0 ([#621](https://github.com/PhyberApex/hibiki/issues/621)) ([d5fe505](https://github.com/PhyberApex/hibiki/commit/d5fe5053e47b4a15cd166f65a16bae1a917514b9))
* **deps:** update dependency @anthropic-ai/sdk to v1 ([#626](https://github.com/PhyberApex/hibiki/issues/626)) ([199711d](https://github.com/PhyberApex/hibiki/commit/199711d1dbb05808cef74687eb9f56df5b03d8a9))
* **security:** move secret-at-rest encryption to the async safeStorage API ([#630](https://github.com/PhyberApex/hibiki/issues/630)) ([8b78559](https://github.com/PhyberApex/hibiki/commit/8b78559eb41212bdf8b2ffb870d0c49529eb0da8))

## [1.6.0](https://github.com/PhyberApex/hibiki/compare/v1.5.0...v1.6.0) (2026-10-15)


### Features

* **frontend:** app-level toast store and component ([#530](https://github.com/PhyberApex/hibiki/issues/530)) ([f590356](https://github.com/PhyberApex/hibiki/commit/f590356e526c0bd460ac4a5401b48f6459ba4e5a))
* **hotkeys:** compact keycap recorder on Effect cards, shared chip style, unwrapped IPC errors ([#534](https://github.com/PhyberApex/hibiki/issues/534)) ([c61c8e2](https://github.com/PhyberApex/hibiki/commit/c61c8e2f55f1b5b5b309f86f055e59697d160184))
* **hotkeys:** global shortcut lifecycle, IPC forwarding and Target-addressed dispatch ([#532](https://github.com/PhyberApex/hibiki/issues/532)) ([3d7792f](https://github.com/PhyberApex/hibiki/commit/3d7792f674cd70fbe68d4765daaeccc84cf1ef55))
* **hotkeys:** hotkey recorder, key chips, Settings Hotkeys section and Diagnostics ([#533](https://github.com/PhyberApex/hibiki/issues/533)) ([bff1cc6](https://github.com/PhyberApex/hibiki/commit/bff1cc64da9032f0901d76cfb3f64766b6a55c81))
* **logs:** log every action, state change and failure, plus voice encryption diagnostics ([#504](https://github.com/PhyberApex/hibiki/issues/504)) ([afb874e](https://github.com/PhyberApex/hibiki/commit/afb874e7d529533bc9740b001800b44bb9c6ccb4))
* **logs:** make local preview and the hibiki:// protocol visible in the log ([#506](https://github.com/PhyberApex/hibiki/issues/506)) ([4918958](https://github.com/PhyberApex/hibiki/commit/49189580f35d96446d165bc610f0420fa5aabbbb))
* **logs:** write a main-process log file and expose it in Settings ([#498](https://github.com/PhyberApex/hibiki/issues/498)) ([0f5e910](https://github.com/PhyberApex/hibiki/commit/0f5e910bb6e3b2ec0f4c54761efcd9d18de56dfa))
* **onboarding:** Welcome offers local play as an equal path, Discord token optional ([#528](https://github.com/PhyberApex/hibiki/issues/528)) ([9d193ce](https://github.com/PhyberApex/hibiki/commit/9d193cef12946900b6211b70020f0a672653ae66))
* **player:** Local Target sink streams the backend mix to the renderer ([#526](https://github.com/PhyberApex/hibiki/issues/526)) ([9031cdd](https://github.com/PhyberApex/hibiki/commit/9031cddd69fcf5bb6f31d5f9fcd9c0a2a6d90c49))
* **player:** Output Target model with active Target and per-Target master volume ([#525](https://github.com/PhyberApex/hibiki/issues/525)) ([045874a](https://github.com/PhyberApex/hibiki/commit/045874a254ba04f48280acbf164e62b19fe01b01))
* **scenes:** hotkey model with uniqueness rules, export stripping and Settings persistence ([#531](https://github.com/PhyberApex/hibiki/issues/531)) ([7799056](https://github.com/PhyberApex/hibiki/commit/7799056a0f5c1356ae84130960c059fcf26a8d25))
* **scenes:** Scene view routes to the active Output Target ([#527](https://github.com/PhyberApex/hibiki/issues/527)) ([e762ac4](https://github.com/PhyberApex/hibiki/commit/e762ac49c5805c504a2d5169c164a432e801640c))
* **scenes:** show per-Effect progress, timer and Stop control on Effect cards ([#512](https://github.com/PhyberApex/hibiki/issues/512)) ([14aa56d](https://github.com/PhyberApex/hibiki/commit/14aa56d7ae5379c5a9d82c4e89a3ffe566eb797c))


### Bug Fixes

* **audio:** keep the voice player alive on coarse Windows timers ([#502](https://github.com/PhyberApex/hibiki/issues/502)) ([b428d4f](https://github.com/PhyberApex/hibiki/commit/b428d4f28da3153082b5f0ddb13c21c7e5e84ee7))
* **audio:** mix concurrent inputs per packet instead of in alternating solo bursts ([#505](https://github.com/PhyberApex/hibiki/issues/505)) ([5b38577](https://github.com/PhyberApex/hibiki/commit/5b3857724ae2b25f1515b62e5bf14409c0af750e))
* handle Squirrel install/update/uninstall events before booting the app ([#500](https://github.com/PhyberApex/hibiki/issues/500)) ([74d0465](https://github.com/PhyberApex/hibiki/commit/74d0465502b69567cf8187d9be285c877808d479)), closes [#499](https://github.com/PhyberApex/hibiki/issues/499)
* **test:** make the test suite pass on Windows ([#508](https://github.com/PhyberApex/hibiki/issues/508)) ([65075b4](https://github.com/PhyberApex/hibiki/commit/65075b41f41b778e263fad346687ee99d9ed2890))

## [1.5.0](https://github.com/PhyberApex/hibiki/compare/v1.4.0...v1.5.0) (2026-10-12)


### Features

* **docs:** redesign the GitHub Pages site as a battle map ([#476](https://github.com/PhyberApex/hibiki/issues/476)) ([9251076](https://github.com/PhyberApex/hibiki/commit/925107654c07b8f7d8b3fbe40694d40d5a055eff))
* **docs:** screenshots, FAQ, comparison page, privacy page and Umami ([#478](https://github.com/PhyberApex/hibiki/issues/478)) ([c9d5bb5](https://github.com/PhyberApex/hibiki/commit/c9d5bb5deb7259f90572d900a2b0c6003a1b84c4))
* **welcome:** replace the start screen with a minimal typographic one ([#482](https://github.com/PhyberApex/hibiki/issues/482)) ([208b852](https://github.com/PhyberApex/hibiki/commit/208b8523772a6f79df43b1d1b2ddaa39bcb312ff)), closes [#481](https://github.com/PhyberApex/hibiki/issues/481)


### Bug Fixes

* **audio:** bound mixer input queue so backend playback stops running away ([#483](https://github.com/PhyberApex/hibiki/issues/483)) ([948cada](https://github.com/PhyberApex/hibiki/commit/948cadadc27ba55302ab2e3a6310aab7131ca2bd))
* **deps:** update dependency @anthropic-ai/sdk to ^0.133.0 ([#491](https://github.com/PhyberApex/hibiki/issues/491)) ([6ad3c64](https://github.com/PhyberApex/hibiki/commit/6ad3c6492f270ce3ee81eb8382ce8464c8cc22a8))
* **electron:** stop hibiki:// file responses crashing the main process on cancel ([#486](https://github.com/PhyberApex/hibiki/issues/486)) ([8284053](https://github.com/PhyberApex/hibiki/commit/82840530f216e1e79e22512ad5f02dbd38a3a89c))

## [1.4.0](https://github.com/PhyberApex/hibiki/compare/v1.3.0...v1.4.0) (2026-10-11)


### Features

* **registry:** add seven showcase scenes and link the scene packs ([#474](https://github.com/PhyberApex/hibiki/issues/474)) ([35382da](https://github.com/PhyberApex/hibiki/commit/35382da9347bd7a09d017641a6f63d68da489051))


### Bug Fixes

* **browser:** make browser tab creation non-blocking ([#473](https://github.com/PhyberApex/hibiki/issues/473)) ([95aaaea](https://github.com/PhyberApex/hibiki/commit/95aaaea110a8356a34a3616a9af6959597702cc0))
* **deps:** update dependency @anthropic-ai/sdk to ^0.132.0 ([#469](https://github.com/PhyberApex/hibiki/issues/469)) ([d44f937](https://github.com/PhyberApex/hibiki/commit/d44f9379daab0278e762b5f095aaad3f4ffbd378))
* **docs:** keep bold words inline in setup steps ([#459](https://github.com/PhyberApex/hibiki/issues/459)) ([aa15f4d](https://github.com/PhyberApex/hibiki/commit/aa15f4d8a5604ea0b16035570a61b70d864039a1))
* **electron:** allow CORS media requests on the hibiki:// scheme ([#472](https://github.com/PhyberApex/hibiki/issues/472)) ([dafd519](https://github.com/PhyberApex/hibiki/commit/dafd5194aad5937a10faa009ea5c239886e7ddaf))
* **scenes:** reload the sound library after importing a scene ([#470](https://github.com/PhyberApex/hibiki/issues/470)) ([68c9668](https://github.com/PhyberApex/hibiki/commit/68c966893301507ce3579f6b0690a66aed56fd97))

## [1.3.0](https://github.com/PhyberApex/hibiki/compare/v1.2.0...v1.3.0) (2026-10-07)


### Features

* **audio:** add JS/WASM backend decoder module and ADR-0003 ([#440](https://github.com/PhyberApex/hibiki/issues/440)) ([89f33e2](https://github.com/PhyberApex/hibiki/commit/89f33e286896d11c7beb859bd096518a0cc06da6))
* **audio:** auto-recover or tear down voice connections on Discord disconnect ([#427](https://github.com/PhyberApex/hibiki/issues/427)) ([c9f2e11](https://github.com/PhyberApex/hibiki/commit/c9f2e11d7d12ed5908e099d863e95fb6ba4c8d77)), closes [#411](https://github.com/PhyberApex/hibiki/issues/411)
* **audio:** support overlapping music streams per guild ([#436](https://github.com/PhyberApex/hibiki/issues/436)) ([97aa9e4](https://github.com/PhyberApex/hibiki/commit/97aa9e425d547f4425c6145d23d47f5a80d78b6e)), closes [#432](https://github.com/PhyberApex/hibiki/issues/432)
* **config:** add persisted Scene fade length setting ([#435](https://github.com/PhyberApex/hibiki/issues/435)) ([7134433](https://github.com/PhyberApex/hibiki/commit/7134433b38abe4c62fb106892aea97ab794a2136))
* **config:** encrypt Discord token and Claude Vision key at rest ([#428](https://github.com/PhyberApex/hibiki/issues/428)) ([11cfbe6](https://github.com/PhyberApex/hibiki/commit/11cfbe628cc06d55f496f858aa8295b760aac2a1))
* **player:** persist master volume, remove dead volume API ([#453](https://github.com/PhyberApex/hibiki/issues/453)) ([9d479ff](https://github.com/PhyberApex/hibiki/commit/9d479ff127f2f91c53a4445537bf4a19ae870e4d))
* **player:** play Scene Ambience through the backend decoder ([#451](https://github.com/PhyberApex/hibiki/issues/451)) ([185e2ed](https://github.com/PhyberApex/hibiki/commit/185e2edce24cfc85c96cca25e6a42340804534ed)), closes [#417](https://github.com/PhyberApex/hibiki/issues/417)
* **player:** play Scene Effects through the backend decoder ([#452](https://github.com/PhyberApex/hibiki/issues/452)) ([7509a6c](https://github.com/PhyberApex/hibiki/commit/7509a6cf5b4f4dd5abc4ca22b3b22b6ff717a5b6))
* **player:** play Scene Music through the backend decoder ([#450](https://github.com/PhyberApex/hibiki/issues/450)) ([b89bf07](https://github.com/PhyberApex/hibiki/commit/b89bf07bc6eebaca8512126d9b8c6dbacf800d03))
* **scenes:** allow overlapping Effect playback ([#424](https://github.com/PhyberApex/hibiki/issues/424)) ([b4cb656](https://github.com/PhyberApex/hibiki/commit/b4cb656900c3d3c94762f764e64077173db4efae))
* **scenes:** crossfade on Scene switch instead of cutting to silence ([#439](https://github.com/PhyberApex/hibiki/issues/439)) ([8416bb2](https://github.com/PhyberApex/hibiki/commit/8416bb2c5b53c7a4c102ece692bc8d9f1b5032ef))
* **scenes:** track the playing Scene separately from the open Scene ([#434](https://github.com/PhyberApex/hibiki/issues/434)) ([700e4b5](https://github.com/PhyberApex/hibiki/commit/700e4b529956d70b5699556c00d12cea59062697))
* **storage:** make JSON stores crash-safe with atomic writes and backups ([#421](https://github.com/PhyberApex/hibiki/issues/421)) ([902ee22](https://github.com/PhyberApex/hibiki/commit/902ee22c67d33a9b057bf58921902b71d825d53b))
* **ui:** collapse main window to a compact session layout below 900px ([#429](https://github.com/PhyberApex/hibiki/issues/429)) ([48aad58](https://github.com/PhyberApex/hibiki/commit/48aad583a11a6dfcb5924e53da543cafaf5bfc32)), closes [#413](https://github.com/PhyberApex/hibiki/issues/413)
* **ui:** rhythmic status pulses with accessibility toggles ([#336](https://github.com/PhyberApex/hibiki/issues/336)) ([dfea553](https://github.com/PhyberApex/hibiki/commit/dfea553a4254d2439f49cc89ca8f0f1f80b843d7))
* **vision:** add OpenAI-compatible Vision Provider alongside Claude ([#426](https://github.com/PhyberApex/hibiki/issues/426)) ([e441944](https://github.com/PhyberApex/hibiki/commit/e441944b125b9f0411719e7d5c3f216a322b565a)), closes [#335](https://github.com/PhyberApex/hibiki/issues/335)
* **vision:** Vision to Vibe — match tagged sounds to an image's mood ([#337](https://github.com/PhyberApex/hibiki/issues/337)) ([c615614](https://github.com/PhyberApex/hibiki/commit/c615614818d65d9559f7a29b9c1742d3b9328c41))


### Bug Fixes

* **build:** unbreak packaging on Electron 44 ([#403](https://github.com/PhyberApex/hibiki/issues/403)) ([c3b1b92](https://github.com/PhyberApex/hibiki/commit/c3b1b92dff5b94ad035ea6fe0e0257e7a06891f0))
* **deps:** update dependency @anthropic-ai/sdk to ^0.118.0 ([#344](https://github.com/PhyberApex/hibiki/issues/344)) ([dd8cb37](https://github.com/PhyberApex/hibiki/commit/dd8cb3704c0b9b04c23ee5cb8a0e8c919eb52b0f))
* **deps:** update dependency @anthropic-ai/sdk to ^0.120.0 ([#345](https://github.com/PhyberApex/hibiki/issues/345)) ([9947938](https://github.com/PhyberApex/hibiki/commit/994793852968b0889fccd7cd5ac95a93dd20f9bc))
* **deps:** update dependency @anthropic-ai/sdk to ^0.122.0 ([#353](https://github.com/PhyberApex/hibiki/issues/353)) ([f6c36e6](https://github.com/PhyberApex/hibiki/commit/f6c36e6919f115f1dba3aca327adb4e0436d5bde))
* **deps:** update dependency @anthropic-ai/sdk to ^0.123.0 ([#362](https://github.com/PhyberApex/hibiki/issues/362)) ([eb9b0da](https://github.com/PhyberApex/hibiki/commit/eb9b0da1383109cef64841cfcad7b653c7a2f42b))
* **deps:** update dependency @anthropic-ai/sdk to ^0.124.0 ([#373](https://github.com/PhyberApex/hibiki/issues/373)) ([b9733e3](https://github.com/PhyberApex/hibiki/commit/b9733e36c75a336cc188d4168df0ae9031cf0851))
* **deps:** update dependency @anthropic-ai/sdk to ^0.125.0 ([#380](https://github.com/PhyberApex/hibiki/issues/380)) ([2f723d1](https://github.com/PhyberApex/hibiki/commit/2f723d1290fa4d16e5448db901a31b48a9b3bf18))
* **deps:** update dependency @anthropic-ai/sdk to ^0.126.0 ([#388](https://github.com/PhyberApex/hibiki/issues/388)) ([b2a3bed](https://github.com/PhyberApex/hibiki/commit/b2a3bed7da21ca91b370781fb75d65cd7f52c3a6))
* **deps:** update dependency @anthropic-ai/sdk to ^0.128.0 ([#395](https://github.com/PhyberApex/hibiki/issues/395)) ([aa83382](https://github.com/PhyberApex/hibiki/commit/aa833820000cc53c545b42607bffbe38d7130667))
* **deps:** update dependency @anthropic-ai/sdk to ^0.129.0 ([#423](https://github.com/PhyberApex/hibiki/issues/423)) ([2fd9b98](https://github.com/PhyberApex/hibiki/commit/2fd9b98d79f33085b51fac42ea6146af383152b9))
* **deps:** update dependency @anthropic-ai/sdk to ^0.131.0 ([#444](https://github.com/PhyberApex/hibiki/issues/444)) ([272cabc](https://github.com/PhyberApex/hibiki/commit/272cabc48cb9ab89a4914a10c5c2e8b8563c6d02))
* **deps:** update dependency adm-zip to ^0.6.0 ([#286](https://github.com/PhyberApex/hibiki/issues/286)) ([b5f6d9e](https://github.com/PhyberApex/hibiki/commit/b5f6d9e26b4f3b798877a9cd05272b7fe7bb3bdf))
* **deps:** update dependency dotenv to v18 ([#397](https://github.com/PhyberApex/hibiki/issues/397)) ([6e60e46](https://github.com/PhyberApex/hibiki/commit/6e60e46e7347243ff049020a52d8abb8ef861bc8))
* **deps:** update dependency pinia to v4 ([#290](https://github.com/PhyberApex/hibiki/issues/290)) ([078643c](https://github.com/PhyberApex/hibiki/commit/078643c3234e0bdfe47d628221379211b76434bd))
* **player:** graceful shutdown teardown, drop native @discordjs/opus ([#457](https://github.com/PhyberApex/hibiki/issues/457)) ([035baa8](https://github.com/PhyberApex/hibiki/commit/035baa81d38db72a34fa7c784b78bcd7df387992))
* **pnpm:** fix broken CI build by moving pnpm settings to pnpm-workspace.yaml ([#310](https://github.com/PhyberApex/hibiki/issues/310)) ([647921d](https://github.com/PhyberApex/hibiki/commit/647921da227accc5df75f6550e580da41445a100))
* **pnpm:** override @electron/node-gyp to unblock Renovate lockfile updates ([#321](https://github.com/PhyberApex/hibiki/issues/321)) ([36d28ea](https://github.com/PhyberApex/hibiki/commit/36d28ea90ceb2290b5abf69d902b03d7ba5dcc9f))

## [1.2.0](https://github.com/PhyberApex/hibiki/compare/v1.1.0...v1.2.0) (2026-03-19)


### Features

* Plugin system ([#103](https://github.com/PhyberApex/hibiki/issues/103)) ([80e72cb](https://github.com/PhyberApex/hibiki/commit/80e72cb52691e9e9dbcfa02ffbe47c0dff300ef7)), closes [#102](https://github.com/PhyberApex/hibiki/issues/102)
* Plugin system revamped ([#105](https://github.com/PhyberApex/hibiki/issues/105)) ([44f9e99](https://github.com/PhyberApex/hibiki/commit/44f9e999935f214188b12ec0c24dd30c25c99d65))
* UX improvements for plugin system ([#108](https://github.com/PhyberApex/hibiki/issues/108)) ([26e7161](https://github.com/PhyberApex/hibiki/commit/26e716165570b49c21f2b27e6eb585d292533b53))


### Bug Fixes

* Build of index ([#106](https://github.com/PhyberApex/hibiki/issues/106)) ([c289852](https://github.com/PhyberApex/hibiki/commit/c289852f5822a67b5da0453e1af5210c1ee47c57))
* UI improvements ([#109](https://github.com/PhyberApex/hibiki/issues/109)) ([0378ecb](https://github.com/PhyberApex/hibiki/commit/0378ecb09e73d75d71ad70066aacaca8fef47244))
* Update cozy-tavern.json ([#107](https://github.com/PhyberApex/hibiki/issues/107)) ([fea40dd](https://github.com/PhyberApex/hibiki/commit/fea40ddb6de1adedb9aa47f587ed965770b5803b))

## [1.1.0](https://github.com/PhyberApex/hibiki/compare/v1.0.0...v1.1.0) (2026-03-15)


### Features

* Remove splash screen on the start of the app ([#81](https://github.com/PhyberApex/hibiki/issues/81)) ([1619fc1](https://github.com/PhyberApex/hibiki/commit/1619fc11f6286cd41ec954553c10f589f5954b1b))
* UI rework ([#94](https://github.com/PhyberApex/hibiki/issues/94)) ([14ada77](https://github.com/PhyberApex/hibiki/commit/14ada77d530b12065f888c327587fa5d652b5799))
* Update electron to 39 ([#80](https://github.com/PhyberApex/hibiki/issues/80)) ([8c22680](https://github.com/PhyberApex/hibiki/commit/8c22680e63c314a19a4068fb9689813c2c5bc889))
* Update electron to 41 and node to 24 ([#84](https://github.com/PhyberApex/hibiki/issues/84)) ([b425f56](https://github.com/PhyberApex/hibiki/commit/b425f56d8221020c8c8f7218fe3c336247c3cbd2))


### Bug Fixes

* Audio not working in streaming ([#78](https://github.com/PhyberApex/hibiki/issues/78)) ([e936043](https://github.com/PhyberApex/hibiki/commit/e9360433929540da0d5dc9a99cdc604c2adb6566))
* **deps:** update dependency dotenv to v17 ([#77](https://github.com/PhyberApex/hibiki/issues/77)) ([6abcfae](https://github.com/PhyberApex/hibiki/commit/6abcfae3cab2ccf71fa5121934a06b621dbbf954))

## [1.0.0](https://github.com/PhyberApex/hibiki/compare/v0.4.0...v1.0.0) (2026-03-10)


### ⚠ BREAKING CHANGES

* Complete overhaul!

### Features

* Add slash-commands ([#44](https://github.com/PhyberApex/hibiki/issues/44)) ([ba7ef6b](https://github.com/PhyberApex/hibiki/commit/ba7ef6b9440384570429f0b102f89aae434eda6b))
* Better media management ([#55](https://github.com/PhyberApex/hibiki/issues/55)) ([f5690fa](https://github.com/PhyberApex/hibiki/commit/f5690fa63f140c70fea768f76b366b3de343ced3)), closes [#51](https://github.com/PhyberApex/hibiki/issues/51)
* **bot:** If bot crashes we now are able to joing again and retain state ([#18](https://github.com/PhyberApex/hibiki/issues/18)) ([ed98368](https://github.com/PhyberApex/hibiki/commit/ed983682d2662a8ba76fe7341e9f8b134ff9da35))
* Initial commit ([8abcbca](https://github.com/PhyberApex/hibiki/commit/8abcbca6572705c077062290b3f26bc624d222bc))
* Switch to electron version ([3d550ec](https://github.com/PhyberApex/hibiki/commit/3d550eceb4781aef672b772f421b3d03e594942a))
* **volume:** Added possibility to control volume ([#6](https://github.com/PhyberApex/hibiki/issues/6)) ([6433bf4](https://github.com/PhyberApex/hibiki/commit/6433bf4b4e608fba40ff6e7bc722b91051f3b718))
* **web:** Reworked UI for playback ([19b9a06](https://github.com/PhyberApex/hibiki/commit/19b9a06a1eddfcf80f9ea16f256c70b84849c9c7))
* **web:** Reworked UI for playback ([#29](https://github.com/PhyberApex/hibiki/issues/29)) ([19b9a06](https://github.com/PhyberApex/hibiki/commit/19b9a06a1eddfcf80f9ea16f256c70b84849c9c7))


### Bug Fixes

* **deps:** Reverted discord voice update ([#14](https://github.com/PhyberApex/hibiki/issues/14)) ([309902b](https://github.com/PhyberApex/hibiki/commit/309902b7b068d1b7d96aef30c8cf7ee2991c94ea))
* **deps:** update dependency @discordjs/voice to ^0.19.0 ([#11](https://github.com/PhyberApex/hibiki/issues/11)) ([693e78c](https://github.com/PhyberApex/hibiki/commit/693e78cb294b2bad6f32542a1a40a07262b0b44f))
* **deps:** update dependency @discordjs/voice to ^0.19.0 with adding davey for it to work ([#17](https://github.com/PhyberApex/hibiki/issues/17)) ([78dc850](https://github.com/PhyberApex/hibiki/commit/78dc850ed265fae370e0605b49cdc17a1d390efa))
* **deps:** update dependency discord-api-types to ^0.38.0 ([#16](https://github.com/PhyberApex/hibiki/issues/16)) ([60db843](https://github.com/PhyberApex/hibiki/commit/60db8431cdc14a39bd48c74427fa6fb882bd2c07))
* **deps:** update dependency multer to v2 ([#25](https://github.com/PhyberApex/hibiki/issues/25)) ([589c799](https://github.com/PhyberApex/hibiki/commit/589c799e3e76e0f216415f2cc5bdf5d4b9ba2939))
* **deps:** update dependency uuid to v13 ([#26](https://github.com/PhyberApex/hibiki/issues/26)) ([1704a38](https://github.com/PhyberApex/hibiki/commit/1704a38046577a9243186e04502bf6e9c08040b0))
* **text:** Fixed the !menu / !panel not working ([#7](https://github.com/PhyberApex/hibiki/issues/7)) ([bc8e421](https://github.com/PhyberApex/hibiki/commit/bc8e42191d96b1dbeff1d5e06a2b341461439ab9))

## [0.4.0](https://github.com/PhyberApex/hibiki/compare/hibiki-v0.3.0...hibiki-v0.4.0) (2026-02-21)


### Features

* Add slash-commands ([#44](https://github.com/PhyberApex/hibiki/issues/44)) ([ba7ef6b](https://github.com/PhyberApex/hibiki/commit/ba7ef6b9440384570429f0b102f89aae434eda6b))

## [0.3.0](https://github.com/PhyberApex/hibiki/compare/hibiki-v0.2.0...hibiki-v0.3.0) (2026-02-16)


### Features

* **web:** Reworked UI for playback ([19b9a06](https://github.com/PhyberApex/hibiki/commit/19b9a06a1eddfcf80f9ea16f256c70b84849c9c7))
* **web:** Reworked UI for playback ([#29](https://github.com/PhyberApex/hibiki/issues/29)) ([19b9a06](https://github.com/PhyberApex/hibiki/commit/19b9a06a1eddfcf80f9ea16f256c70b84849c9c7))


### Bug Fixes

* **deps:** update dependency multer to v2 ([#25](https://github.com/PhyberApex/hibiki/issues/25)) ([589c799](https://github.com/PhyberApex/hibiki/commit/589c799e3e76e0f216415f2cc5bdf5d4b9ba2939))
* **deps:** update dependency uuid to v13 ([#26](https://github.com/PhyberApex/hibiki/issues/26)) ([1704a38](https://github.com/PhyberApex/hibiki/commit/1704a38046577a9243186e04502bf6e9c08040b0))

## [0.2.0](https://github.com/PhyberApex/hibiki/compare/hibiki-v0.1.1...hibiki-v0.2.0) (2026-02-15)


### Features

* **bot:** If bot crashes we now are able to joing again and retain state ([#18](https://github.com/PhyberApex/hibiki/issues/18)) ([ed98368](https://github.com/PhyberApex/hibiki/commit/ed983682d2662a8ba76fe7341e9f8b134ff9da35))


### Bug Fixes

* **deps:** Reverted discord voice update ([#14](https://github.com/PhyberApex/hibiki/issues/14)) ([309902b](https://github.com/PhyberApex/hibiki/commit/309902b7b068d1b7d96aef30c8cf7ee2991c94ea))
* **deps:** update dependency @discordjs/voice to ^0.19.0 ([#11](https://github.com/PhyberApex/hibiki/issues/11)) ([693e78c](https://github.com/PhyberApex/hibiki/commit/693e78cb294b2bad6f32542a1a40a07262b0b44f))
* **deps:** update dependency @discordjs/voice to ^0.19.0 with adding davey for it to work ([#17](https://github.com/PhyberApex/hibiki/issues/17)) ([78dc850](https://github.com/PhyberApex/hibiki/commit/78dc850ed265fae370e0605b49cdc17a1d390efa))
* **deps:** update dependency discord-api-types to ^0.38.0 ([#16](https://github.com/PhyberApex/hibiki/issues/16)) ([60db843](https://github.com/PhyberApex/hibiki/commit/60db8431cdc14a39bd48c74427fa6fb882bd2c07))

## [0.1.1](https://github.com/PhyberApex/hibiki/compare/hibiki-v0.1.0...hibiki-v0.1.1) (2026-02-15)


### Bug Fixes

* **text:** Fixed the !menu / !panel not working ([#7](https://github.com/PhyberApex/hibiki/issues/7)) ([bc8e421](https://github.com/PhyberApex/hibiki/commit/bc8e42191d96b1dbeff1d5e06a2b341461439ab9))

## [0.1.0](https://github.com/PhyberApex/hibiki/compare/hibiki-v0.0.1...hibiki-v0.1.0) (2026-02-15)


### Features

* Initial commit ([8abcbca](https://github.com/PhyberApex/hibiki/commit/8abcbca6572705c077062290b3f26bc624d222bc))
* **volume:** Added possibility to control volume ([#6](https://github.com/PhyberApex/hibiki/issues/6)) ([6433bf4](https://github.com/PhyberApex/hibiki/commit/6433bf4b4e608fba40ff6e7bc722b91051f3b718))

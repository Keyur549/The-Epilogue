# જ્ઞાન શોધ - The Epilogue

Gujarati real-time Quiz-Bingo game. Host projector par Question chalave, Players potana phone par 5x5 Card ma jawab shodhi tap kare. Players **Zone** (team) ma ramey che, ane Mode-2 thi Zone vachche **Mega Chaos** pan chale.
Stack: Node.js + Express + Socket.IO (backend), `host.html` ane `player.html` (frontend). Render par deploy karay.

## Game flow
1. Host `/host` (athva `/admin`) par login kari **Room** banave ane Zone ni list aape. Lobby ma Room QR / link dekhay, Players join kare (Zone fakt Host ni list ma thi).
2. Game **3 Mode** nu che: **Mode-1 Sudarshan Shield**, **Mode-2 Mavtar Krupa**, **Mode-3 Divya Ashirvad Daav**. Questions ma `Mode 1` / `Mode-2` / `મોડ 3` ni header line lakho to te header nikhe na Questions te Mode na gana, nahi to server Questions ne 3 bhaag ma vahenchi de.
3. **Card = 25 jawab (5x5).** Darek Mode na pool ma thi random: Mode-1 = 8, Mode-2 = 8, Mode-3 = 9 jawab (`CARD_SPLIT`).
4. Darek Mode ni shuruat: pehla **Mode Intro** (~8.6 sec, projector ane player par), **pachhi j** player par **Sankalp** nu pop-up aave (60 sec). Player Sankalp chuntya pachhi athva time puro thay tyare "બંધ કરો · Card જુઓ" button thi card par jai shake. Mode puro thay tyare **Karm Chakra** (wheel) chale, pachhi nava Mode no Intro.
5. Host Question puchhe (Timer default 30 sec, Host badli shake, Pause / Resume / Skip / Undo). Player Card par jawab wala khana par tap kare. Ek Question mate ek j khanu (Double Mark vapro to 2). Jawab na hoy to card par kai dabavvanu nathi.
6. Card na khana na rang: green = sacho, red = khoto, yellow = e jawab puchhayo pan player e dabavyo nathi.
7. Host **Result Reveal** kare: Winners ek pachhi ek, Zone result, Scratch Card, Certificates / Event Report.

## Score (Final Score = Net Score)
| Mode | Sacho | Khoto | Hidden khana | Life Line |
|---|---|---|---|---|
| 1 Sudarshan Shield | +1 | **0** (negative nahi) | ⭐ +3 | koi nahi |
| 2 Mavtar Krupa | +1 | **-1** | ⭐ +3, 💣 khoto hoy to vadhu -2 | Zone Madad, Zone Pukar, Double Mark |
| 3 Divya Ashirvad Daav | +1 | **-1** | 💎 +10, ⭐ +3, 💣 khoto hoy to vadhu -2 | Bonus Streak, Card Swap, Line Lock |

- Hidden khana (Mode pramane card par chhupa): Mode-1 ma 2 ⭐; Mode-2 ma 2 ⭐ + 2 💣; Mode-3 ma 1 💎 + 2 ⭐ + 2 💣. ⭐/💎 fakt **sacho jawab** hoy tyare male; 💣 fakt **khoto jawab** hoy tyare nuksan kare.
- **🎁 Mystery Question** (3 Question): sacho jawab hoy to +1, +2 ke +3 (darek player mate random).
- **🗳 Zone Vote** (2 Question): Zone na player vote kare; Zone no vote sacho nikle to Zone ne +3 (darek Vote Question).
- **Sankalp** (darek Mode ni shuruat ma): player **4, 6 ke 8** sacha jawab no sankalp le.

| Sankalp | Puro thay to | Na thay to |
|---|---|---|
| 4 sacha | +5 | -2 |
| 6 sacha | +10 | -5 |
| 8 sacha | +15 | -7 |

  Sankalp na lo to 4 gani'le. **Zone Pratigya:** Zone na 60% player sankalp puro kare to Zone ne +10, nahi to -10.
- **Zone bonus:** Zone card ni darek Line +3 (maximum 5 Line), Zone Full House +15, ane Zone Vote bonus. Player nu **Final Score = potano score + Zone bonus**.

## Life Lines (darek Life Line game ma 1 var; ek Question ma ek j; Question chalu hoy tyare)
Je Life Line mate jawab **tamara card ma hovo jaroori che** (Madad/Pukar/Double Mark/Bonus Streak) te jawab card ma na hoy to e vaprai nahi ane kharch pan thato nathi.

**Mode-2 (Zone mate):**
- 🤝 **Zone Madad:** Zone ma ochha ma ochha **2** (`ZM_MIN`) bija player e pehla answer aapyo hoy to Zone na answer batave.
- 📣 **Zone Pukar:** Zone ne puchho; pehla **5** (`PUKAR_MAX`) Zone saathi (je answer kari chukya) madad kare. Madad karnar ne +1; jo teno jawab sacho hoy to +2.
- ✌️ **Double Mark:** te Question mate **2 khana** dabavi shako. Ek sacho to +1 (biju khoto hoy to 0, nuksan nahi, 💣 pan nahi). Banne khota to fakt ek no -1.

**Mode-3 (potanu):**
- 🔥 **Bonus Streak:** Chaalu Question thi shuru, te pachhi puchhayela **3 Question** jenu jawab tamara card par hoy. Ae 3 badha sacha to **+10**, ek pan khoto/chukai gayo to **-5**; adhuro rahe to 0.
- 🔀 **Card Swap:** potana card na **be ekdum khali (na dabavelā) khana** ni jagya badli shako (jawab, Mode ane hidden item sathe jay).
- 🔒 **Line Lock:** ek Line (row / column / diagonal) game bhar mate **lock**; Mega Chaos ena khana ne hilavi shake nahi.

## 💥 Mega Chaos (Zone -> bija badha Zone) - Mode-2 thi
- Mode-1 ma Chaos nathi. Mode-2 ane Mode-3 ma Zone na **50% online player** (minimum 2) Chaos mate vote kare to Chaos chalu thay (player par "(3/5)" jevo count dekhay). Vote **poori game** sudhi yaad rahe.
- Chaos **badha bija Zone** par jay (je Zone e Chaos karyo tena par pachho nahi). Hit thayela player ni card ma khana **hile** (answered khana pan), pan koi full row/column/diagonal of marks kaayam na rahe; locked Line (Line Lock) ane Zone Kavach vala player bache.
- **🛡 Zone Kavach (silent, player-wise):** je player **3 sacha jawab lagataar** (card par hoy tevā Question ma) aape tene Kavach male; te player par Chaos ni asar na thay. Phari lagataar 3 sacha jawab thi Kavach phari male. Chaos fakt te player nu card chhodi de, **bounce nathi**.

## Karm Chakra (darek Mode pachhi, Host wheel phirave)
| Karm | Asar |
|---|---|
| ⚖️ Nyay | Darek Zone na **sauthi ochha 10%** player ne **+2** |
| ⚡ Zadap | Sauthi jaldi sacho jawab apnar ne +3 |
| 💡 Prakash | Host je player ne chune tene +3 |
| 🌿 Ashirvad | Sauthi ochha average vala Zone ne +4 |
| 🔥 Agni | Sauthi vadhu average vala Zone ne -2 |
| 🌪️ Toofan | Sauthi vadhu khota jawab vala Zone ne -2 |

## Winners
- **1 Line, 2 Line, 3 Line, 4 Line, 5 Line, Full House:** je player e te Line(s) pura **sacha jawab** thi sauthi pehla **Claim** kari te winner (score par nathi, claim time par).
- **3rd / 2nd / Overall Champion:** Final Score ranking.
- **Zone Full House ane Best Zone:** Zone na lock ane average Score par.

## Player screen
- Join par Zone Host ni list ma thi select. Player screen par Zone vs Zone nathi.
- Sankalp / Mode Intro / Karm Chakra full-screen pop-up ma aave; niche motu "બંધ કરો · Card જુઓ" button.
- Mega Chaos block card ni **niche** (scroll karine Card mate jagya maley).

## Host ni khaas suvidhao
- Projector view, Room QR, Timer controls, Mode Intro / Sankalp / Karm Chakra, **Result Reveal**, **Certificates & Report** (host.html), Life Line vaparash na count (Madad, Pukar, Double Mark, Bonus Streak vagere).

## Questions (Room banavta j "Questions" box ma paste karo)
```
તમારો પ્રશ્ન?::સાચો જવાબ
```
- Athva `Question - Answer` / `Question:Answer`. Khali rakho to built-in Questions vaparase.
- Mode header: alag line ma `Mode 1`, `Mode-2`, `મોડ 3` lakho; tena pachhi na Questions te Mode na.
- Photo: line ma `[img:q1.jpg]` (file `public/qimg/` ma) athva `[img:https://...jpg]`.
- Audio: line ma `[audio:song.mp3]` (file `public/qaudio/` ma) athva `[audio:https://...mp3]`.

## Scratch Card ni Images (Net Score pramane)
Player ne Result pachhi Scratch Card male. Net Score na Level pramane ek Image dekhay. Images aa folder ma: `public/scratch/` (athva repo na root ma `level1.png ... level7.png`).

| File | Level | Net Score |
|---|---|---|
| level1.png | 👑 જ્ઞાન સમ્રાટ | 77+ |
| level2.png | 🌟 જ્ઞાન ચેમ્પિયન | 55 - 76 |
| level3.png | ⭐ તેજસ્વી તારલો | 38 - 54 |
| level4.png | 🚀 ઉગતો સિતારો | 20 - 37 |
| level5.png | 🌱 નવું અંકુર | 1 - 19 |
| level6.png | 🔥 સંઘર્ષ યોદ્ધા | 0 |
| level7.png | 💪 હિંમતવાન | 0 thi ochho |

Level nu aadhar: aa game no nominal maximum ~110 (25 sacha + hidden khana 28 + Sankalp 45 + Bonus Streak 10 + Mystery ~4). Level 1 ~70%, Level 2 ~50%, Level 3 ~35%, Level 4 ~18%. Zone bonus upar thi male.

Image badalva mate e j naam ni navi image GitHub ma upload kari junī replace karo (Render fari deploy thay). Image kadhi nakho to Level ma Image vagar Scratch Card bane (error nathi).

### Scratch Card ni line (Message) badalvi
Badhi lines `messages.json` ma che (GitHub ma Edit karo, Commit karo, Render fari deploy thay).
- `levels` ma 7 Level che (upar thi niche). `min` = te Level mate ochha ma ochho Net Score (chhello Level `null` = baki na badha).
- `tier` = nanu naam, `head` = moti headline, `texts` = prerana lines (ek Player ne ek aave), `spiritual` = adhyatmik lines, `tips` = niche ni 💡 salah, `{n}` ni jagya e sankhya aave.
- Line umervā/kadhva mate `[ ]` ni andar `"lakhan",` rakho; chhelli line pachhi alpviram na rakho.
- Level `min` badlo to `player.html` ma pan (`SC_DEF`) same value rakho; player pehla `messages.json` vanche che, bhool thay to built-in lines vaparase.


## Run / Deploy
```
npm install
npm start          # http://localhost:3000
```
- **Render (free):** GitHub repo -> New Web Service -> Build `npm install` -> Start `npm start`. Public URL badha players ne aapo.
- **Ek j event mate:** `ngrok http 3000` (laptop chalu rakhvu padse).
- Darek game ni **alag repo / alag Render service** rakho (ek ma bijani files upload na karo).
- **Host login:** `admin` / `gyan2026`. Badalva mate `server.js` na top par `HOST_ID` / `HOST_PW`, athva environment variables `HOST_ID` / `HOST_PW`.
- **Limitation:** data server ni RAM ma rahe che. Restart/redeploy thay to rooms clear. 500-700 players mate Render free plan nu load-test nathi thayu; moti event pehla 5-10 (pachhi 100-200) players sathe rehearsal karo, ane paid plan vichari juo.
- Players: login nathi. Name + Avatar + Room Code (QR/link) nakhi Join, ane **Zone Host e aapeli list ma thi j select** kare (navo Zone jate lakhi shakatu nathi; server pan list sivay no Zone reject kare che). Host e Zone list pehla aapvi pade. Same Name + same Zone ek room ma ek j var; duplicate name "Name (2)" bane.

## Files
- `server.js` - backend (Express + Socket.IO), badhi game logic
- `host.html` - Host dashboard + Projector (overlay)
- `player.html` - Player screen
- `config.json` / `messages.json` / `layout.json` - settings, Scratch Card messages, layout
- `package.json` - dependencies (express, socket.io)

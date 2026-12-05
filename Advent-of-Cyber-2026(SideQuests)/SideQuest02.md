# Advent of Cyber 2026 — Side Quest 2: Box Office

**Room:** AoC 2026 Side Quest 2 — *Box Office*
**Category:** File Forensics
**Difficulty:** Medium
**Points:** 60
**Flag format:** ABC-DEFGH (three letters, hyphen, five letters)

---

## Story

Word of the stunt at Cypher Creek reached Mt. Ransommit overnight. The Bandit Yeti cut into the diner's broadcast with a taunting rhyme and a single video file, daring the group to find what he'd hidden inside it. No target machine this time — the whole challenge lives in one MP4.

The Yeti's rhyme is the brief for the whole challenge:

> One careless click, and down you all fell,
> Now stuck on my mountain, and freezing as well.
> The trail to the top is a gate that I guard,
> And the key that you crave, I have hidden it hard.
> But I'm feeling quite festive, so here is your start:
> This humble little message is hiding a part.
> So look deep within, it's the game that we play.
> I'll see you up top, or not, either way.

The two lines that matter most: **"this humble little message is hiding a part"** (something's embedded) and **"it's the game that we play"** (the hidden thing is itself interactive).

---

## Step 1 — Ruling out the obvious hiding spots

A challenge video like this usually hides data in one of a handful of places, so each gets checked in turn:

- **Metadata / comment tags** — checked, nothing present.
- **Audio spectrogram** — a classic trick is to hide an image or text in the sound as a visual pattern. Extracting the audio and rendering its spectrogram showed only the Yeti's speech waveform — nothing drawn into it.
- **Video frames** — sampled frames across the file; just his animated talking face, no steganographic artifacts.

All three dead ends, which means the payload isn't hidden *in* the media streams — it has to be hidden in the **container** itself.

---

## Step 2 — Reading the MP4's atom structure

An MP4 file is a tree of boxes ("atoms") — `ftyp`, `moov`, `mdat`, and so on. Listing the file's top-level atoms turned up a `free` atom of **7,487 bytes** at the end of the file.

A `free` atom is specified to be empty padding. A padding atom that large is immediately suspicious — that's exactly the kind of place a CTF author hides a second payload, because ordinary players and most tools skip right over it.

Opening that atom's contents revealed two things:

1. A riddle, in plain text.
2. A 64-byte block of hex, followed by several more kilobytes of binary data.

The riddle:

> A video I leave for the fools who ascend,
> but films become fangs when the first bytes you bend.
> Strike the head from the reel, sixty-four runes overwrite,
> and the elf beneath wakes to greet you tonight.

Reading it line by line:

- **"Strike the head from the reel"** — remove/replace the start of the video file.
- **"sixty-four runes overwrite"** — replace exactly the first 64 bytes.
- **"the elf beneath wakes"** — *elf* → **ELF**, the Linux executable format.

And the hex block that followed began with `7f454c46` — the bytes `\x7fELF`, the magic number every Linux ELF binary starts with. The block was exactly 64 bytes: the size of a standard ELF header.

The riddle was, essentially, step-by-step instructions for weaponizing the file.

---

## Step 3 — Turning the video into a program

The hidden ELF header:

```
7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000
```

The rest of the program (several more KB of x86-64 machine code) was *already sitting in the same free atom*, right after the riddle and the header text — it just needed a valid ELF header pointing at it to become executable. The original video bytes effectively become the new "program's" padding; Linux's loader only cares about what the ELF header and program headers tell it to map, not what else is in the file.

Rebuilding it from a copy of the original video:

```bash
cp challenge.mp4 yeti_game.elf
echo 7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000 \
  | xxd -r -p | dd of=yeti_game.elf conv=notrunc
chmod +x yeti_game.elf
```

This writes the 64-byte ELF header over the **first 64 bytes only** of the copied file. The video's own container metadata (`ftyp`, `moov`, etc.) gets overwritten; the embedded game code further into the file is untouched. The result is a **polyglot**: the same bytes are a playable video *and*, once patched, a runnable Linux executable.

> ⚠️ Before running any untrusted binary pulled out of a challenge file, disassemble it first. This one only writes text/colour codes to the terminal and exits — no file or network syscalls — so it's safe to run in a sandbox or the AttackBox. Never run an unknown ELF from a challenge on your main machine without checking it first.

---

## Step 4 — The hidden program is a game

Running the patched ELF draws a small bordered terminal board using coloured text and block characters — a **Sokoban-style puzzle game**, which is exactly "the game that we play" the Yeti's rhyme promised.

- Controls: arrow keys / WASD to move, `u`/`z` to undo, `r` to reset, `q` to quit.
- On-screen prompt: *"To get the flag, push crates A B C D onto letter tiles."*
- The board has a row of letter tiles reading **`BCD FGHIJ`** — 3 letters, a gap, 5 letters, matching the required flag shape `ABC-DEFGH` exactly, with the gap standing in for the hyphen.
- The rule given in-game: once all four crates are pushed onto tiles, **their final positions must read in ascending order left to right** (i.e., crate A ends up left of crate B, B left of C, C left of D).

---

## Step 5 — Solving the puzzle programmatically

Rather than play the Sokoban board by hand, the board was reconstructed from the terminal output (floor and wall cells are distinguishable by background colour), and a short breadth-first search was run over every reachable game state to find valid crate placements satisfying the ascending-order rule.

Exactly **one** final arrangement satisfies `A < B < C < D` left to right:

| Crate | Final tile |
|---|---|
| A | D (3rd tile) |
| B | F |
| C | I |
| D | J |

Substituting each crate's letter into its tile on the row `BCD FGHIJ` gives:

```
B C A _ B G H C D
```

(the `_` is the gap, standing in for the flag's hyphen)

Which reads out as the flag:

```
BCA-BGHCD
```

Because the solver found exactly one valid final arrangement under the stated ordering rule, this is the unique solution — it doesn't need to be re-confirmed by playing the board manually to trust it, though doing so by hand reproduces the same win state and is a good sanity check.

---

## 🚩 Flag

```
BCA-BGHCD
```

---

## Key Takeaways

1. **Container formats have "dead" regions that tools and casual viewers skip** — an oversized `free`/padding atom in MP4, trailing bytes after an EOF marker in other formats, APPEND-style slack space, etc. are classic places to stash a second payload. Always enumerate a container's structure, not just its rendered content.
2. **A file can be a legitimate polyglot of two formats** — only the first bytes usually decide which parser claims it (ELF's magic number vs. MP4's `ftyp` box), so overwriting a small header region can "promote" one interpretation over another without touching the rest of the data.
3. **Always disassemble before executing** an unknown binary recovered from a challenge, even in a throwaway sandbox — confirm it has no filesystem or network side effects before running it.
4. **When a puzzle is interactive and state-space search is feasible, automate the solve** rather than play it by hand — reconstructing a small board from text/colour output and running BFS/DFS over reachable states is fast, verifiable and avoids manual trial and error.

---

*Writeup by yashbhure009 -> Github github.com/yashbhure009*

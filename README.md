# dikey-seri — skills for serialized vertical story videos

> **Language note:** the skills themselves are written in **Turkish** (`Türkçe`) and are meant for Turkish-language channels. This README is in English. Bu repodaki skill'ler Türkçedir; Türkçe özet aşağıda.

Two [Claude Code](https://claude.com/claude-code) skills for faceless, character-driven vertical series (Instagram Reels, TikTok, YouTube Shorts): one to **start a new series**, one to **produce the next episode** of a running series.

They were distilled from a real 12-episode experiment on a Turkish animated drama series (a young man trying to reopen an internet café in 30 days, where viewers vote A/B in the comments). The rules are what changed the numbers: comments went from ~0-2 per episode to ~4 per episode, viewers stayed longer, and monthly Instagram views rose from ~14k to ~20k. The data and sources are in [`olcum.md`](skills/seri-bolum/references/olcum.md); it is one channel and a small sample, so treat it as evidence, not proof.

## The skills

| Skill | Use it when | What it does |
|---|---|---|
| [`seri-olustur`](skills/seri-olustur/SKILL.md) | You want a brand-new series | Chooses the format (interactive A/B vs. linear mystery), tests the premise, plans 20 episodes with a 7-episode first act that can end cleanly if the series doesn't take off, writes character / voice / location cards and the series bible, sets rules for episode 1 |
| [`seri-bolum`](skills/seri-bolum/SKILL.md) | A series is running and you need the next episode | Reads the bible and the winning vote, does cultural research, writes a ~40 s script built to hold viewers in the first 3-8 seconds and to get comments, tests it with a 3-viewer panel and a second model, produces emotional per-character voices, has a listening model check every line, builds the scene, gets the video reviewed, and runs a delivery checklist |

## Key rules (short version)

- **First line is a question to the viewer**, ≤7 words, with "you": *"Would you call the father you're not speaking to?"*
- **The hardest moment lands at second 3-8.** Recap is one breath, after second 10. Never open with "Previously…" or "Day 8, cash 26,150".
- **~40 seconds**, ~2.3 words/second. End on the decision; no "follow for more" tail.
- **Both A/B options must cost something**, and be personal (honesty, family, money), not technical.
- **Every side character speaks in their own voice** with emotion-directed TTS (e.g. ElevenLabs `eleven_v4` with `[whispering]` tags); a model that can listen checks each line.
- **Frame 0 is a moving close-up of a face**; reaction bubbles in the first seconds; nothing frozen for more than ~1.5 s; what the line says is what the screen shows.
- **5 relevant hashtags**, original files only (no other app's watermark), a pinned theory question, reply to every comment in the first hour.
- Measure every episode: % still watching at 3 s and 8 s, completion, comments, shares.

## Install

Claude Code plugin:

```
/plugin marketplace add ahmetyasinn1/dikey-seri-skills
/plugin install dikey-seri@dikey-seri
```

Or copy the folders by hand:

```
git clone https://github.com/ahmetyasinn1/dikey-seri-skills
cp -r dikey-seri-skills/skills/* ~/.claude/skills/
```

The skills are tool-agnostic: they mention ElevenLabs, Gemini and a 3D render engine as examples, but any TTS, listening model and renderer works. Nothing in them needs an API key.

## Türkçe özet

İki skill: **`seri-olustur`** sıfırdan dikey dizi kurar (format seçimi, öncül testi, 7 bölümde kapanabilen kademeli plan, karakter/ses/mekân kartları, seri defteri). **`seri-bolum`** süren dizinin yeni bölümünü baştan sona üretir (kültür araştırması, ilk 3 saniye kuralları, senaryo testi, duygulu ve karaktere özel ses, sesi dinleyen modelle kontrol, sahne kuralları, video denetimi, teslim listesi). Kurallar gerçek bir Türkçe dizinin 12 bölümlük denemesinden çıktı; veriler `olcum.md` içinde.

## License

MIT

# PRG742 Practice Lab

A single-link practice lab for Programming 742 (ASP.NET Core MVC + EF Core). Built for Shivaar, with Carina, from Mr Lunga / Mr T. Aphane module sources.

**Live (pinned after each publish):** open `index.html` on this commit via rawcdn, for example:

https://rawcdn.githack.com/Shiv0130/prg742-practice-lab/2e5214abf334d66de26c26e574aa555ff8d8040a/index.html

(That SHA is recorded in `version.json` so the lab can self-update.)

Exam: Friday 4 December 2026 (Africa/Johannesburg). Scope: the eight exam pointers plus Learner Guide chapters 1–6. Chapter 1 (intro) and Chapter 5 (Auth / RBAC) are included and clearly marked **module, not on pointer list**.

## What’s in it

- Pointer hub (`#/map`) and a page per pointer (`#/pointer/P1` … `P8`, plus Ch1 and Ch5).
- Short lessons with highlighted Study Guide § / page callouts.
- Theory questions with rubric marking: type an attempt, then Check. The model answer unlocks after you try. Full marks also shows *another way of saying it is…*
- One write-from-scratch C# `#TODO` set per pointer (requirements + a minimal stub, hidden model solution, regex checks). Mr Lunga does not set fill-in-the-blank papers.
- Flow mode (P1–P8 in order) and a timed 3-hour original mock (Section A theory, B models + DbContext, C controller + views) with **Export for Carina**. The Aphane practice paper is not embedded; its nine Carina walkthroughs are linked as *watch after attempting*.
- All Carina videos (8 reteach, 9 practice-paper walkthroughs, and the theory walkthrough at `#/theory`) play inside the lab as small lite copies (`videos_lite/`, 480p, burned-in subs; large files are split into `.b64` parts and reassembled into a Blob URL). Practice-paper walkthroughs stay locked until you attempt. Full-quality files stay in the OneDrive folder. Short YouTube clips (≤ 10 minutes) play from youtube-nocookie with `rel=0`.
- Resources: Vaia set 71309505, the NotebookLM notebook, the GitHub workbook, the OneDrive Carina videos folder, and a short W3Schools list (the same official tutorials also sit on each P1–P8 pointer page). No new keycards. There is no LINQ page on W3Schools; practise LINQ with Carina.

Progress stays in this browser (`localStorage` + IndexedDB `prg742lab`). Use Settings → Download / Share / Load sync file (tolerant gzip codes too) to move it between devices. Themes, XP and streaks are included.

The lab updates itself from `version.json` over raw.githubusercontent.com / rawcdn (it does not call the GitHub API).

C# cannot run in the browser: Check uses regex / string checks, then you reveal and self-mark. Run the same code in Visual Studio or with `dotnet` when you can.

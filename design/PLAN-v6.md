# v6 Plan (resume point) — "پروژه پول کردن"

Approved by user 18-12: **implement every wave below, then push.**
Wave order: M (mobile+beacon) → 0 (boot) → 1 (i18n+test flow) → 2 (motion) → 3 (pages) → 4 (My configs).

## Wave M — mobile-first + dedupe buttons + beacon glow system
- Gold rule: exactly ONE glowing element at a time (`.beacon`, gradient+ring+pulse 2.4s; reduced-motion keeps ring).
- Sub row header: name+chip line 1; [⚡ تست] + chev line 2; "Open" button removed (row tap opens); URL copy link moves into body.
- Sub body: pre-test row `[⚡ تست · نمونه ۳۰]`; post-test sticky results bar `۲۳/۵۰۰ زنده` + [کپی ۱۰ برتر ⭐ beacon] + [نمایش همه] + text link «همه رو کپی». "Send to app" removed from here.
- Modal → mobile bottom-sheet; footer 4 buttons → 2 ([کپی انتخاب‌شده] primary + select-all/none toggle in header).
- Proxy pcard: 3 buttons → 2 ([کپی کانفیگ] + [کپی تنظیمات TG]); "open Telegram" single text link.
- Apps: max 1 primary button per card + text link; Telegram card out of Apps.
- Mobile hero: 3 step chips → one compact line.
- "تست همه سابات": kept as small ghost link (user-decided).

## Wave 0 — boot experience
- 2px top progress bar, determinate over the 3 boot fetches, acc→ok on finish, then fade.
- Fast path: skeleton only if data takes >250ms; skeleton→content crossfade 200ms, zero layout shift.
- Boot error card with "دوباره تلاش" action (no raw e.message).
- One-time hint line in results bar after first successful test (dismissible, persisted).

## Wave 1 — i18n complete + test flow + real dialog
- T() fallback: missing keys → EN (not FA) + console list in dev.
- HELP cards / proxy buttons / toasts / boot error / numbers+percent → I18N.
- alert() → toast with icon + manual-copy action.
- Modal: role=dialog + aria-modal + focus trap + ESC + open/close animation (200ms scale+fade).
- Results filter chips: [همه][زنده][مرده][بررسی‌نشده] + counts.

## Wave 2 — motion tokens
- --dur-1/2/3 (150/250/450) + shared easing cubic-bezier(.22,1,.36,1).
- Tab swap crossfade 150ms + 12px shift (was hard display swap).
- Accordion height animation (0fr→1fr) instead of display:none.
- Live dot soft pulse 1.2s on status change; progress fill → ok color on finish.

## Wave 3 — pages
- Help: live stat strip (configs ≈ Σ subs.json, distinct public sources, protocols, last updated) + "how it works" 3-step pipeline card + "device?" chips with UA auto-detect + recommended client card + import-preservation note (v2rayN dedupe).
- Apps: UA auto-detect → auto-select OS chip + "recommended for your device" badge (Hiddify mobile / v2rayN|mihomo desktop).
- Proxy empty state: 2 mini steps + "تست سریع برای من" (15 samples of first sub → fills list).
- About: only SkyDencer (drop dexster); "SkyDencer" name; interests i1–i6 final.

## Wave 4 — data + "My configs"
- Root cause of "previous configs wiped": v2rayN dedupes host:port on import; auto-refresh replaces group.
- Fix: "My configs" — checked picks persisted in localStorage with timestamp; new button «کپی با قبلی‌ها» = favorites ∪ new (deduped, newest wins) → multi-line paste keeps everything.
- 2-line Help note explaining v2rayN behavior.
- Data: Sub12–15 barry-far (vless, 500 each) already added to subs.json + subscriptions.txt (commit in this wave).

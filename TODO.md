# TODO — personal Boring Notch build

Branch `personal/bugfixes` = upstream `dev` (69cae55) + unmerged bug-fix PRs from
TheBoredTeam/boring.notch. Built by `.github/workflows/personal_build.yml` (ad-hoc signed).

## Now
- [ ] Push branch to own fork and run the Personal Build workflow #build
- [ ] Smoke-test on this Mac: music/visualizer, shelf drops, notification mirroring, menu bar clicks #test

## Merged
- [x] #1609 → #1611 → #1612 runaway Now Playing retries, byte-at-a-time pipe reads, hot paths #perf
  - conflicts: kept dev's event-driven NotificationWatcher; AppleMusic artwork fetched only on track change, through dev's `imageData` filter; ContentView keeps dev's `PowerStatusNotice`
- [x] #1767 TemporaryDrop cache never cleaned (14 GB) #shelf
- [x] #1560 orphaned mediaremote-adapter after crash/kill #media
- [x] #1719 notification mirroring dies after helper / Notification Center restart #notifications
- [x] #1788 clicks pass through to menu bar outside the visible notch #notch
- [x] #1301 Mail/Spark attachment drops (file promises) #shelf
- [x] #1750 keyboard brightness step grid #osd
- [x] #1754 consume key-up for intercepted media keys #media
- [x] #1630 music activity in fullscreen #media
- [x] #1791 closed notch matches physical notch height #notch
- [x] #1734 visualizer cropped in small notches #media
- [x] #1737 seek slider jumps back #media
- [x] #1795 shelf drops in compact mode #shelf

## Next
- [ ] Port #1821 (macOS 27.3 OSD/Notifications permission, AirPods volume) — targets `main`; dev rewrote Volume/BrightnessManager #osd
- [ ] Port #1287 (brightness on active display) — dev rewrote brightness XPC; compare with maintainer draft #1548 #osd

## Later
- [ ] #1797 menu bar overflow covered — macOS 27+ only, overlaps #1788 #notch
- [ ] Pick features worth adding (clipboard history, Bluetooth battery, Pomodoro…) #features

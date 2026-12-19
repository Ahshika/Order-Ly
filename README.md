# Order Ly ☕

**Cafe POS + QR self-ordering.** Customers scan the QR on their table, order from their own phone, pay by wallet / InstaPay (and upload the transfer screenshot), and follow their order live. The cashier, waiters and the bar/kitchen work on the cafe's Wi-Fi — even when the internet is down.

**نظام كاشير للكافيهات + طلب بالـ QR.** العميل يمسح الكود على الترابيزة، يطلب من موبايله، يدفع بالمحفظة أو InstaPay ويرفع صورة التحويل، ويتابع طلبه لحظة بلحظة. والكاشير والويترز والبار والمطبخ شغالين على واي فاي الكافيه حتى لو النت قطع.

![Order Ly](docs/screenshots/linkedin-cover.jpg)

## Features

| Customer (QR web menu) | Cafe (Windows + Android app) |
|---|---|
| Photo menu, Arabic / English | Live table map (busy, bill requested, calling…) |
| Sizes, sugar, extras, notes, suggestions | POS check: move / merge / split, discount, service & tax |
| Name + phone with every order | QR orders inbox with sound alerts (approve or auto-accept) |
| Pay cash, card, Vodafone Cash / wallets, InstaPay + screenshot | Confirm transfers from the screenshot |
| Live status: waiting → preparing → ready → served | Bar / kitchen display + automatic ticket printing per station |
| Call waiter, ask for the bill, pay part of the bill, rate the visit | Recipe-based inventory (auto "sold out"), purchases, suppliers |
| Works on any internet (Wi-Fi or mobile data) | Happy-hour promotions, loyalty points by phone number |
| | Reports: real profit, peak hours, menu engineering, voids |
| | Printable QR cards with the cafe's name and logo |
| | Notifications on phones and PC with a sound per type (new order, table call, transfer, ready, kitchen, print problem), also with the screen locked on Android |
| | Branches: link several cafes with a code and see each one's sales, open checks, register and top items from the main branch |

| | |
|---|---|
| ![Floor](docs/screenshots/app-1-floor.png) | ![Check](docs/screenshots/app-2-check.png) |
| ![QR orders](docs/screenshots/app-3-qr-orders.png) | ![Kitchen](docs/screenshots/app-4-kitchen.png) |
| ![Register](docs/screenshots/app-5-register.png) | ![QR cards](docs/screenshots/qr-cards.png) |

## Reliability

- The cashier PC runs a local server in its own isolate; it **restarts itself** within seconds if it ever stops, and devices reconnect and refresh automatically.
- Heavy work (backups, photo shrinking, Excel) runs in background isolates, so the screen and the server never stall — stress-tested with thousands of orders.
- Load-tested with k6 + Grafana: ramping from 500 to 10,000 orders/minute for 5 minutes with zero failed requests (p95 236 ms) — see [`source/test_load`](source/test_load).
- Freeze watchdog + `logs/` folder + "سجل المشاكل" screen to send diagnostics.
- Daily automatic backups (optionally to a second folder), SQLite health check on start.

## How it works

```
Customer phone ──► Firebase Hosting (menu page) ──► Firebase Realtime DB (inbox)
                                                          │  live (SSE)
Cashier PC: Order Ly app + local server (SQLite) ◄────────┘
     ▲  Wi-Fi (works offline)
Waiter phones • Bar / kitchen tablet • Ticket printers

Other branch PC ──► Firebase (chains/{code}: summary every minute) ──► main branch "الفروع" screen
```

Each branch is its own server with its own database. The main branch makes a link code, the other branch types it and the main branch approves. Only a short summary is shared (sales, open checks, register, top items); menus, checks and staff stay per branch.

## Project layout

| Folder | |
|---|---|
| `source/` | Flutter app (Windows + Android) and the local server (`lib/src/server`). Customer menu + database rules in `source/firebase/`. |
| `license-maker/` | Owner-only tool that issues activation codes. Kept on the owner's machine only: it is not in this repository, and neither is its private signing key. |
| `docs/` | Screenshots. |

```
cd source
flutter test                       # server + logic tests (temporary folders)
flutter test test_stress           # worst-case suite: races, floods, fuzzing, attacks, broken backups (temporary folders)
flutter test test_cloud            # live Firebase end-to-end tests: QR ordering and branch linking (clean up after themselves)
flutter test test_visual --update-goldens   # render UI screenshots
powershell -ExecutionPolicy Bypass -File test_load\run.ps1 -K6 <k6.exe>   # 5-minute load test
powershell -ExecutionPolicy Bypass -File test_load\run.ps1 -K6 <k6.exe> -Script spike.js   # sudden spike + junk requests
powershell -ExecutionPolicy Bypass -File test_load\run_monitored.ps1 -K6 <k6.exe> -Prometheus <prometheus.exe> -Grafana <grafana.exe>   # same, with live Prometheus + Grafana
cd test_web; npm install; cd ..; powershell -ExecutionPolicy Bypass -File test_web\run.ps1   # customer QR menu in Chromium/WebKit/Firefox (Playwright, Firebase mocked) + real-server contract
powershell -ExecutionPolicy Bypass -File test_security\zap_scan.ps1 -Zap <zap.cmd>   # OWASP ZAP active scan on a temporary server
flutter build apk --debug --target-platform android-x64; powershell -ExecutionPolicy Bypass -File test_android\run.ps1 -Avd <avd>   # real app on an emulator (Appium), worst-case flows
powershell -ExecutionPolicy Bypass -File tool\build_release.ps1   # Setup.exe + APKs
```

Built with Flutter, Dart (shelf + SQLite), Firebase Hosting & Realtime Database.

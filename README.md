<h2 align="center">🌐 Live: <a href="https://campus-mithra.vercel.app/">https://campus-mithra.vercel.app/</a></h2>

<p align="center"><img src="docs/readme/hero.svg" width="100%" alt="Campus Mithra: your friend on campus, in your language. Built for BIET, Davanagere."></p>

<p align="center">
  <a href="https://campus-mithra.vercel.app/"><img src="https://img.shields.io/badge/Live_website-56b49c?style=for-the-badge&logo=vercel&logoColor=white" alt="Live website"></a>
  <a href="https://campus-mithra.vercel.app/app"><img src="https://img.shields.io/badge/Android_app-7d8dd6?style=for-the-badge&logo=android&logoColor=white" alt="Android app"></a>
  <a href="docs/SETUP.md"><img src="https://img.shields.io/badge/Setup_guide-ee7a22?style=for-the-badge&logo=readme&logoColor=white" alt="Setup guide"></a>
  <img src="https://img.shields.io/badge/Team-Tony_Stark-d9472b?style=for-the-badge&labelColor=1d1a16" alt="Team Tony Stark">
</p>

<p align="center">
  A voice kiosk, website, student app and admin dashboard for <b>Bapuji Institute of Engineering and Technology, Davanagere</b>.<br>
  Ask in English, ಕನ್ನಡ or हिन्दी. Get an answer from BIET's own records. Walk there with your phone.
</p>

## How it works

<p align="center"><img src="docs/readme/journey.svg" width="100%" alt="1. Ask: hold the button and speak. 2. Answer: spoken, shown, with a QR code. 3. Walk: live GPS along campus paths."></p>

<p align="center"><img src="docs/readme/stats.svg" width="100%" alt="33 knowledge files, 449 answer topics, 3 languages plus mixes, 63 acre campus, 4 connected surfaces"></p>

## What it does

<p align="center"><img src="docs/readme/features.svg" width="100%" alt="Voice kiosk, AI Planner, document scan, live navigation, student voice, push notices, campus life, admin dashboard"></p>

<table align="center">
<tr>
<td align="center" width="33%"><img src="apps/student_mobile/assets/characters/mithra.webp" width="170" alt="Mithra, the animated mascot"><br><b>Ask Mithra</b></td>
<td align="center" width="33%"><img src="apps/student_mobile/assets/characters/phone.webp" width="170" alt="A phone showing a campus QR code"><br><b>Scan the QR</b></td>
<td align="center" width="33%"><img src="apps/student_mobile/assets/characters/map.webp" width="170" alt="A campus map with a walking path"><br><b>Walk there</b></td>
</tr>
</table>

## Architecture

<p align="center"><img src="docs/readme/architecture.svg" width="100%" alt="The ESP32 kiosk talks over USB to the kiosk PC, which runs speech, retrieval, the answering model and the grounding check. The PC reads live campus data from the Next.js API, backed by Firebase and shared with the website and student app."></p>

## No made-up answers

<p align="center"><img src="docs/readme/trust.svg" width="100%" alt="Signed data, search gate, prompt rules and grounding check. Anything unsupported gets: I do not know about that."></p>

## Hardware

<p align="center"><img src="docs/readme/hardware.svg" width="100%" alt="ESP32 wired to an INMP441 microphone, talk button, ESP32-CAM, touch TFT, MAX98357A amplifier with speaker, and the kiosk PC over USB"></p>

Full wiring: [kiosk](docs/HARDWARE.md) · [camera](camera/README.md)

## Built with

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,arduino,python,fastapi,ts,nextjs,react,tailwind,flutter,dart,firebase,vercel&perline=12" alt="C++, Arduino, Python, FastAPI, TypeScript, Next.js, React, Tailwind, Flutter, Dart, Firebase, Vercel">
</p>
<p align="center">
  <b>Voice</b> Sarvam AI, edge-tts &nbsp;·&nbsp; <b>Answers</b> Qwen 2.5 on Ollama, or Gemma &nbsp;·&nbsp; <b>Planner and documents</b> OpenAI &nbsp;·&nbsp; <b>Motion</b> Remotion
</p>

## Run it

<details>
<summary><b>Kiosk server and client</b></summary>

```powershell
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
ollama pull qwen2.5:3b
ollama pull embeddinggemma
Copy-Item .env.example .env
Copy-Item kiosk\.env.example kiosk\.env
.\start.ps1
```

No kiosk hardware? Run `.\start.ps1 -NoEsp32` to use the PC's microphone and speakers.

</details>

<details>
<summary><b>Kiosk firmware</b></summary>

```powershell
cd firmware
pio run -t upload --upload-port COM9
```

</details>

<details>
<summary><b>Website and admin dashboard</b></summary>

```bash
cd apps/campus_web
npm install
cp .env.example .env.local
npm run dev
```

</details>

<details>
<summary><b>Student app</b></summary>

```bash
cd apps/student_mobile
cp .env.example .env
flutter pub get
flutter run --dart-define-from-file=.env
```

</details>

<details>
<summary><b>Project map</b></summary>

| Folder | What is inside |
|---|---|
| [firmware/](firmware/) · [camera/](camera/) | ESP32 kiosk and ESP32-CAM code |
| [server/](server/) · [pc_client.py](pc_client.py) | AI pipeline and the USB bridge to the kiosk |
| [kb/](kb/) | BIET knowledge base: admissions, fees, cutoffs, hostels, placements and more |
| [apps/campus_web/](apps/campus_web/) | Website, admin dashboard and campus API |
| [apps/student_mobile/](apps/student_mobile/) | Flutter student app |
| [firebase/](firebase/) · [kiosk/](kiosk/) | Security rules and seed data · kiosk API contract |
| [docs/](docs/) | [Setup](docs/SETUP.md) · [Architecture](docs/ARCHITECTURE.md) · [Deploy](docs/DEPLOY_VERCEL.md) · [Testing](docs/TESTING.md) |

</details>

<p align="center"><img src="docs/readme/footer.svg" width="100%" alt="Developed by Yadava HC, team Tony Stark, for BIET Davanagere"></p>

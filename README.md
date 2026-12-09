# Undersea Autonomy Travel Companion (Offline PWA)

Static GitHub Pages build of the offline-first foldable study companion for MIT/WHOI open-academic self-study:
- **Full-Width Focus Reader & Font Zoom (`Vol 00–05`)** with `A− / A+` sizing, `Full Read` unfolded single-pane focus mode, pre-compiled KaTeX math fonts, and 17 inline vector diagrams
- **Offline LaTeX & Study PDF Library (8 PDFs)** precached for Airplane Mode, including **Master Curriculum & Lesson Audit (`UNDERSEA_AUTONOMY_CURRICULUM_AUDIT.pdf`)**, **Phase I Lesson Guide & LaTeX Formula Summary (`Phase1_Lesson_Reference_Summary.pdf`)**, and **Study Volumes `00–05`**
- **Interactive Break-It Labs** for Vol 00 (3-Thrust Scrutiny), Module 01 (Marine NED / Current Drift / RK4), and Module 02 (Bayes / 2D Kalman Filter Ellipses / $\chi^2$ NIS Fault Gate)
- **FSRS v5 Cover-Screen Micro-Drills** & **Pre-Compiled Socratic Trees**
- **Zoomable Math Scratchpad** with 20px edge-swipe padding and 3-posture Pixel Fold layouts

### Install & Read Offline on Pixel 11 Pro Fold (Chrome)
1. Open **https://gfinley.github.io/undersea-autonomy-pwa/** in Chrome while online (tap **Open PDF** / **PDFs** anytime, or switch unfolded displays to **Full Read** and **A− / A+** for comfortable reading).
2. Wait 2–3 seconds for the Workbox service worker to precache all volumes, fonts, and all 8 PDFs.
3. Tap **⋮ → Add to home screen → Install**.
4. Works in **Airplane Mode** — every volume, interactive lab, drill, scratchpad, and PDF opens directly from local cache.

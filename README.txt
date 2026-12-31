Atishay Jain - personal website (static, no build step)

  index.html          homepage (cavern)
  projects/           Projects - LHR 2027 car scroll-through
  adventures/         Adventures - summits above the clouds

Links between pages are relative, so the folder works on any static host
(GitHub Pages, Netlify, Vercel, Cloudflare Pages) or at a sub-path.
Only outside request: Google Fonts (Sora).

Preview locally (pages need a server, not file://):
  cd "C:\Users\atishay\Documents\NotLHR\website"
  python -m http.server 8000
  then open http://localhost:8000/

Built 2026-12-31 from the three Claude artifacts (homepage v1798608341,
Projects v1798707941, Adventures v1798700766). 177 files, ~67 MB.

# Indore Complaint Helper

A single-file web app for Indore residents. Type a civic problem in English, Hindi (हिंदी) or Hinglish and it:

- picks the likely category: waste, water and sewage, streetlights and electricity, roads, construction and encroachment, public health and stray animals
- shows the right department with call buttons and an open or closed badge (Indian time)
- lets you add photos or a short video, share your location, and send a ready message by WhatsApp, SMS, copy or the phone's Share sheet

## Run it

Open `index.html` in a browser. There is nothing to install and no server. To host it, turn on GitHub Pages for this repo (Settings > Pages > deploy from `main`).

## Good to know

- Phone numbers and hours were collected on 12 Dec 2026 from public listings and official pages. IMC office hours come from unofficial listings. Numbers change, so confirm them.
- Photos, video and location stay on the device. The page sends nothing to any department; the person sends the message themselves. WhatsApp and SMS links cannot attach files, so use Share on a phone or the Indore 311 app.
- Matching uses fixed keyword lists, not a trained model.
- This is not an official government app.

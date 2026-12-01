Singapore URA Building Setback & Envelope Simulator

https://keng14.github.io/ura-simulator

Educational simulator for the building envelope under Singapore URA planning rules: setbacks, road buffers, GFA from GPR, the 40% commercial quantum, and road reserve vesting. It has 2D CAD, 3D massing, sun and wind views, and a Site Map overlay on OpenStreetMap-based tiles.

Not for compliance submission. Results are approximate and must be verified against the current Master Plan, Planning Rules and Planning Act before any real application.

Features
Rule engine with unit tests (node --test)
2D and 3D views, plus a split view
Sun path, shadows, and monsoon wind presets
Site Map: pin the plot, align the front to a road, overlay the envelope via MapLibre
Onboarding with presets: flat & condo, commercial, mixed commercial, or blank land
English, Thai, and Chinese interface
Usage

Open index.html in a modern browser. The 3D and 2D views work offline. The Site Map needs internet to load MapLibre and map tiles.

Development
npm install
node build.mjs     # builds dist/
node --test        # runs rule-engine tests
Limitations
Neighbouring building heights are approximate and are not used for compliance checks.
Shadows cover only the designed envelope, not neighbouring buildings.
Not tested on a real mobile device with live tiles.
Licence

Add your preferred licence here.

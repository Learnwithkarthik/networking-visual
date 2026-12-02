# GCP Networking Visual

A static, bilingual (English and Telugu) interactive learning site. No backend, build tools, API keys or cloud resources required.

## Run locally
Extract the ZIP and open `index.html` in Chrome or Edge. Keep `lessons.js` and `assets/` next to it.

## Publish to GitHub Pages
1. Create a public repository named `gcp-networking-visual` on GitHub.
2. Extract the ZIP. Open the extracted `gcp-networking-visual` folder.
3. In GitHub select **Add file > Upload files**. Upload the contents of the folder, including `assets/`, not the outer folder. `index.html` must be at the repository root. Commit to `main`.
4. Open **Settings > Pages**. Under Build and deployment choose **Deploy from a branch**, `main`, `/ (root)`, and Save.
5. Once the Pages deployment succeeds, open the URL shown in Settings > Pages, typically `https://YOUR-USERNAME.github.io/gcp-networking-visual/`.

## Use the lessons
Choose a lesson in the sidebar. Overview displays the approved infographic where available; Packet flow displays an animated SVG network simulation. Next/Previous move between steps; Replay restarts animations; Pause freezes them. Keyboard: arrow keys, R, Space. Lesson URLs include a hash for direct linking.

## Topics
Shared VPC, VPC Peering, Serverless VPC connectivity, NCC, Cloud Router/BGP, Static vs Dynamic routes, HA VPN/Classic VPN, Interconnect types and limits, VLAN attachments, redundancy, PSC and Cloud NAT.

The four infographic images are static teaching illustrations; packet flows are simplified simulations, not live network tests. Cloud Router and NCC are control-plane constructs, not forwarding appliances. The notes clarify illustrative managed-service placements and bandwidth distinctions. Each lesson links to official Google Cloud documentation. Check current product quotas before production design.

## Edit
Edit `lessons.js` to change lesson content, nodes, edges and highlighted paths. Edit `index.html` for layout and styles. The four images reside in `assets/`.

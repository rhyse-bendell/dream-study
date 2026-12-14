# DreamLab

A lightweight, offline-capable browser diary for a prospective longitudinal study of sleep, dream recall and dream phenomenology. Protocol v1.0 uses separate participant-night records, standardized evening and morning questionnaires, optional narratives and camera observations, revision history and research exports.

## Run

Download `index.html` and open it in a modern browser, or serve the repository root with `python -m http.server 8000` and visit `http://localhost:8000`. No build or dependencies required.

For mobile access via GitHub Pages, open repository Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save. The expected URL after deployment is https://rhyse-bendell.github.io/dream-study/.

## Daily procedure (survey-first UI v1.1; protocol v1.0 unchanged)

1. Choose participant R or J and the date the sleep session began.
2. Complete Before bed; save the entry.
3. On waking, independently dictate any dream narrative in your private study chat before discussing dreams or reviewing footage. Complete Morning survey and save, including on nights with no recall.
4. Use Copy note header for ChatGPT to attach the selected night ID, participant and report timestamp to dictated narratives, camera observations, experiments and reflections. Optional in-app text fields remain available; do not enter narratives twice. Describe observable behavior rather than infer sleep stage. The daily progress indicators count saved core answers; structured supplementary questions are expanded by default. Morning opens by default before noon, evening afterward.
5. Export a full JSON backup regularly; use CSVs for analysis and Copy for ChatGPT for discussion.

Unknown, not applicable, zero and unrecorded are distinct. No recalled experience does not establish absence of dreaming. The custom dream questionnaire is exploratory, not a validated scale. Keep the protocol version stable during collection and document changes.

The UI update preserves the original questionnaire fields, scoring anchors, protocol version, storage key and export schema. Chat notes are not synchronized automatically; export or preserve them privately for later linkage by night ID and participant.

## Privacy and storage

This public repository contains application code only. Participant labels are generic. Never commit participant records, recordings, bedroom footage, transcripts, backups or sensitive notes. The app stores entries in browser localStorage, not GitHub; localStorage is not encrypted or protected by an app login. Devices, browsers and origins have separate stores. Export before switching from a local file to a hosted page, clearing browsing data or changing devices; import backups as appropriate. Keep backups in a private, access-controlled location outside this repository. There is no server-side data collection or automatic sync. Obtain both participants' consent for any recordings, review, retention or sharing; either may exclude private material. Do not upload intimate footage to this repository.

## Research limitations

Two participants in a shared environment constitute an exploratory dyadic case study. Self-reports and camera observations do not verify sleep stages or establish the presence or absence of subjective experience. Obtain institutional guidance before formal human-subjects research where applicable.

---
name: find-workspace-note-or-clip
description: "Find a previously saved note, clip or converted item by its topic, keyword or title. Use for requests like « retrouve ma note » or “find the clip I saved.”"
---

# Find a saved item

Work in the workspace the user identified. Search notes with `note_list` and clips with `clip_list`. If the item came from a converted selection, use `object_list` for that type. Compare the returned titles and available text with the request. For a stored document identified in those results, use `document_search` with its workspace and object ID; for supplied text, search only that text. `command_search` lists interface commands and cannot find saved content.

Check archived items when relevant. Follow available pagination and report the scope actually covered. If an item is ambiguous, give the matching titles and sources. An empty or truncated response only describes the list or document read. If the workspace is protected, use the protected panel with the owner; never ask for a key in the chat. Do not create, edit, export or archive items during retrieval.

Examples: « Retrouve le clip que j’ai enregistré sur la facture » / “Find my saved invoice clip.” A request to save a new clip goes to capture. A request to compare two texts goes to comparison.

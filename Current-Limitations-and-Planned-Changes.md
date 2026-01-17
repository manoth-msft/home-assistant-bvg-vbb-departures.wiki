# Current Limitations
This document outlines the known shortcomings of the current BVG/VBB Home Assistant integration and highlights potential enhancements for future development. It serves as a living reference for ongoing work and design decisions.

## Known, complex bugs
- None

## Documentation
- The documentation evolved gradually as the integration matured, which means the structure is now somewhat inconsistent.
- Documentation available in English only, despite target audience is mainly german-speaking (making an assumption here).
- The integration is not leveraging the native BVG/VBB API, but rather a 3rd party integration of the API. This should be mentioned much clearer.

## Configuration Flow
- The initial configuration flow works well, but there is no flow for re‑configuration and no guidance on the implications of creating duplicates.
- Decommissioning a stop currently requires manually deleting the corresponding entry.

## Integration Quality
- The integration is not vetted against the Integration Quality Ranking from HA (Bronze, Silver, Gold, Diamond).
- No listing in 'official' HACS or HA repo.
- Integration's domain is not unique.

# Planned Changes

## Documentation
- Re-write install instructions for manual installation.
- Provide documentation in German as well.
- Re-structure the **Contributions** section, move to end.
- Add collapsable sections.

# Repo setup
- Integrate buttons on top (e.g. stars, downloads, HA version)
- Check if repo settings allow external contributions.

## Configuration flow
- Add message at the end of flow on how to re-edit the just-created entry or create another entry.
- Explore and implement re-configuration flow.
- Explore and implement 'delete' flow.

## Integration Quality
- Implement scaffolding for Integration Quality scaling.
- Validate if current way of exposing the entities as a sensor (?) is the right way.
- Explore impact of changing the integration's domain.

## Committed Features not covered above
- None

## Feature backlog (not committed)
- Hide certain lines/connections (free text field)
# Sprint 3 – Eventual Connectivity Strategy

## Objective

For Sprint 3, UniMarket defines an eventual connectivity strategy so the app can behave correctly under unstable, intermittent, or unavailable network conditions. This is especially relevant in the university context, where users may switch between campus Wi-Fi, mobile data, or temporary signal loss.

Our goal is not to make the whole application fully offline. Instead, we define safe behavior for each implemented functionality depending on whether it is read-oriented, delay-tolerant, or consistency-sensitive.

## Why this strategy is necessary

From Sprint 1, UniMarket already identified weak connectivity, graceful degradation, cached listings, queued actions, and resilient messaging as relevant quality scenarios. From Sprint 2, the Android client already includes Home, Listing Detail, Messages, Chat, Create Listing, analytics, and temporary image handling. Sprint 3 extends those existing flows with explicit eventual connectivity behavior instead of treating connectivity failures as generic errors. :contentReference[oaicite:0]{index=0} :contentReference[oaicite:1]{index=1}

## Strategy by functionality type

### Read-heavy functionalities
These are functionalities where the user mainly consumes information:
- Home / Browse Listings
- Listing Detail
- Messages List
- Manage Products

For these flows, UniMarket follows a **cache then network** strategy:
- first load the most recent local data available
- then refresh from the backend when connectivity is available

### Delay-tolerant actions
These are actions that can be safely stored and retried later:
- sending a chat message
- saving a listing draft
- logging analytics events

For these flows, UniMarket follows a **queue and retry** strategy:
- if the request cannot be completed immediately, it is stored locally
- the app retries synchronization when connectivity returns

### Consistency-sensitive actions
Some flows should not simulate success locally when the backend is unavailable.

In the current Android implementation, the clearest case is the manual **exchange completion signal**, which currently exists only as an analytics event and not yet as a real marketplace state transition. Because of that, UniMarket should not assume successful completion locally without backend confirmation.

> At this stage, UniMarket does not implement an in-app payment gateway. Payment happens outside the platform. The app currently supports coordination, analytics logging, and listing browsing, but not a full payment or reservation workflow. :contentReference[oaicite:2]{index=2}

## Eventual connectivity scenarios

### Scenario 1 – Opening Home without internet
If the user opens Home while offline, the app should load previously cached listings. If no cached data exists, the app should show an informative empty state. Once connectivity returns, the app should refresh from the backend.

### Scenario 2 – Opening a previously viewed listing while offline
If the user opens a listing that was already loaded before, the app should show the stored local version. If that listing was never cached, the detail should be shown as unavailable without connection.

### Scenario 3 – Losing connectivity while browsing or filtering listings
If connectivity is lost while the user is browsing, the app should keep the last available results instead of clearing the screen. Refresh should be retried when the network returns.

### Scenario 4 – Sending a chat message without connectivity
If a message cannot be delivered immediately, the app should keep it as a pending action and retry delivery when connectivity becomes available again. This is consistent with the resilient messaging scenario defined in Sprint 1. :contentReference[oaicite:3]{index=3}

### Scenario 5 – Creating a listing while connectivity is lost
If the seller is filling the Create Listing form and connectivity is lost, the form data should be preserved locally as a draft. Final publication should only be allowed when the device is online again.

### Scenario 6 – Logging analytics when connectivity fails
If analytics services are temporarily unavailable, the app should keep the core user flow working and retry event delivery later. Analytics failures should not break browsing, messaging, or listing creation flows. This is aligned with the degraded continuity and observability principles already defined in Sprint 1. :contentReference[oaicite:4]{index=4}

## Architectural support

To support this strategy, the application follows this interaction model:

**UI -> ViewModel -> Repository -> Local Storage + Remote API**

For Sprint 3, this is supported by:
- local persistence for listings, messages, drafts, and pending actions
- repository logic that decides whether to use local data, remote data, or both
- retry logic for delayed actions
- temporary cache storage only for camera images before Cloudinary upload
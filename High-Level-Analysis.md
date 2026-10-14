# High Level Analysis

This page shows who uses TaxiScope NYC, what they can do, and how those actions group into the five epics.

## Use-Case Diagram

![TaxiScope NYC use-case diagram](assets/diagram_use_case.png)

There are two actors:

- **Commuter** is anyone who rides or plans to ride. Our three personas (Alex, Priya, and Marcus) all use the same features, so they are shown as one actor. They differ in their goals, not in what the system lets them do.
- **Administrator** keeps the data accurate and moderates community content.

**Authenticate account** is used by both actors. Epic 1 (exploring zone demand and fares) works without an account.

## Epics, Actors, and Use Cases

| Epic | Actor | Use cases | Personas served |
| --- | --- | --- | --- |
| **1. Explore Zone Demand & Fares** | Commuter | Search and browse taxi zones; explore demand heatmap; view fare ranges and trip duration; find best and worst travel windows; compare pickup and destination zones | Alex, Priya, Marcus |
| **2. Personalize & Plan Trips** | Commuter | Authenticate account; save routes and comparisons; create leave-by trip plan; suggest cheaper nearby pickup zone | Alex, Priya |
| **3. Compare Taxi vs. Rideshare** | Commuter | Compare taxi vs. rideshare; submit fare report | Marcus |
| **4. Ride-Sharing & Messaging** | Commuter | Post or join a shared ride; message other riders | Alex, Priya |
| **5. Admin & Data Management** | Administrator | Authenticate account; administer data and content (import and aggregate data, manage zone metadata and cleaning rules, moderate reports and ride-share posts); review historical taxi patterns | n/a |

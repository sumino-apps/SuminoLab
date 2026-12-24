# Dependency, Future Scope and Roadmap

Pre-build feasibility, Google Maps API cost-control, and Play Policy analysis.

## Platform, Cost & ToS Dependencies

| Layer | Dependency / Risk | Impact | Mitigation |
| --- | --- | --- | --- |
| **Google Maps Platform API Billing** [S3] | Unbounded `Places Autocomplete` typing, accidental `Route Matrix` $N^2$ calls, or spam `optimizeWaypointOrder` clicks | Sudden `$500–$5,000+` Google Cloud bill | Set hard Google Cloud daily quota caps & budget alerts; debounce search (`400ms+`); keep `Compute Routes Pro` behind paid Pro / strict daily cap; restrict API key to Android package + SHA-1 |
| **25-Waypoint Google Limit** [S3] | `Compute Routes` maxes out at 25 intermediate stops | Cannot serve 50–150 stop parcel drivers natively with Google `computeRoutes` alone | Either position for **5–25 stop** field/SMB routes, or pair OSM/VROOM solver if scaling to heavy couriers |
| **Google Maps Platform ToS** | Prohibits permanent database caching of Google route polylines/coordinates or building competing turn-by-turn navigation | API key suspension | Compute routes on demand; launch Google Maps / Waze app intents for navigation |
| **Location Permissions & Play Policy** | `ACCESS_FINE_LOCATION` + Approximate fallback (`15 Dec` / Jan 27, 2027 Play enforcement) | Store rejection | Activity-scoped foreground location only (unless live route tracking is added); submit Play Console `ACCESS_FINE_LOCATION` declaration |

## Pre-Build Validation Gates (Before Writing UI)

1. **Choose Target Wedge:** Decide between **(A) Smart Distance + 5–25 Stop Trip Optimizer** vs **(B) Courier Route Planner (`$9.99–$14.99/mo`)**.
2. **Verify Google Cloud Quota & Key Restriction Architecture:** Ensure Android key SHA-1 restriction + server/Remote Config kill-switch so a viral spike or bug cannot blow up Google Cloud billing.
3. **Interview 5–10 Target Drivers / Field Users:** Confirm whether 25 stops max is enough for their shift or if they require 50–100+ stops (which would rule out pure Google `computeRoutes`).

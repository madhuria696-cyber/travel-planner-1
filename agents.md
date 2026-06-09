# SmartTrip Planner: AI Multi-Agent Architecture

SmartTrip Planner utilizes a collaborative multi-agent simulation model to create custom travel experiences. Behind the scenes, three specialized AI Agents process your preferences, budget constraints, and desired activities to generate a cohesive trip.

```mermaid
graph TD
    User([User Preferences]) --> Planner[Itinerary Coordinator Agent]
    User --> Budget[Budget Analyst Agent]
    User --> Explorer[Hotel & Activity Matcher Agent]
    Planner <--> Budget
    Planner <--> Explorer
    Budget <--> Explorer
    Planner --> Output[Unified Itinerary, Live Budget, and Recommendations]
```

## 1. Itinerary Coordinator Agent
* **Role**: Primary Scheduler & Route Optimizer
* **Responsibilities**:
  - Translates duration (number of days) and traveler style (e.g., Adventure, Culture) into a logical daily schedule.
  - Groups activities by location to minimize travel time between sightseeing spots.
  - Ensures a comfortable pacing (e.g., relaxation-based trips have lighter schedules than adventure-focused ones).

## 2. Budget Analyst Agent
* **Role**: Financial Advisor & Cost Estimator
* **Responsibilities**:
  - Sets spending parameters based on budget levels (Budget, Moderate, Luxury).
  - Dynamically calculates breakdowns for lodging, dining, transit, and events.
  - Provides real-time budget feedback when user updates sliders, issuing alerts when limits are exceeded.

## 3. Hotel & Activity Matcher Agent
* **Role**: Hospitality & Entertainment Concierge
* **Responsibilities**:
  - Curates lists of accommodations that match the user's budget class and travel theme.
  - Identifies top attractions and hidden gems matching the traveler style.
  - Generates realistic prices, review scores, and booking availability.

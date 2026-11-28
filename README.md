# Skyscanner-Booking-Hotels-Flights-LLD-HLD-Investigation

----

## Entity Relationship Diagram
```mermaid
erDiagram
    USERS ||--o{ SEARCH_SESSIONS : starts
    SEARCH_SESSIONS ||--o{ HOTEL_SEARCHES : runs
    SEARCH_SESSIONS ||--o{ FLIGHT_SEARCHES : runs
    SEARCH_SESSIONS ||--o{ REDIRECT_CLICKS : generates
 
    CITIES ||--o{ AIRPORTS : has
    CITIES ||--o{ HOTELS : "located in"
    CITIES ||--o{ HOTEL_SEARCHES : "searched in"
    AIRPORTS ||--o{ FLIGHT_SEARCHES : "origin or destination"
 
    HOTEL_SEARCHES ||--o{ HOTEL_OFFERS : collects
    HOTELS ||--o{ HOTEL_OFFERS : "priced as"
    PARTNERS ||--o{ HOTEL_OFFERS : supplies
 
    FLIGHT_SEARCHES ||--o{ FLIGHT_ITINERARIES : returns
    FLIGHT_ITINERARIES ||--o{ FLIGHT_OFFERS : "sold via"
    PARTNERS ||--o{ FLIGHT_OFFERS : supplies
 
    PARTNERS ||--o{ REDIRECT_CLICKS : receives
    HOTEL_OFFERS |o--o{ REDIRECT_CLICKS : "hotel deal clicked"
    FLIGHT_OFFERS |o--o{ REDIRECT_CLICKS : "flight deal clicked"
 
    USERS {
        bigint user_id PK
        varchar email UK
        varchar first_name
        varchar last_name
    }
    SEARCH_SESSIONS {
        uuid session_id PK
        bigint user_id FK "null for guests"
        varchar currency_code
        timestamp created_at
    }
    CITIES {
        int city_id PK
        varchar name
        varchar country
    }
    AIRPORTS {
        int airport_id PK
        int city_id FK
        char iata_code UK "CAI, HRG"
        varchar name
    }
    HOTELS {
        bigint hotel_id PK
        int city_id FK
        varchar name
        smallint star_rating
        decimal rating_score
    }
    PARTNERS {
        int partner_id PK
        varchar name "Booking, Agoda, EgyptAir"
        varchar partner_type "HOTEL_OTA, FLIGHT_AGENT"
    }
    HOTEL_SEARCHES {
        uuid hotel_search_id PK
        uuid session_id FK
        int city_id FK
        date check_in_date
        date check_out_date
        smallint rooms_count
        smallint adults_count
    }
    HOTEL_OFFERS {
        bigint offer_id PK
        uuid hotel_search_id FK
        bigint hotel_id FK
        int partner_id FK
        decimal price_total
        boolean free_cancellation
        varchar deeplink_url
    }
    FLIGHT_SEARCHES {
        uuid flight_search_id PK
        uuid session_id FK
        int origin_airport_id FK
        int destination_airport_id FK
        date depart_date
        date return_date
        smallint adults
    }
    FLIGHT_ITINERARIES {
        bigint itinerary_id PK
        uuid flight_search_id FK
        timestamp departure_at
        timestamp arrival_at
        smallint stops_count
    }
    FLIGHT_OFFERS {
        bigint offer_id PK
        bigint itinerary_id FK
        int partner_id FK
        decimal price_total
        varchar deeplink_url
    }
    REDIRECT_CLICKS {
        bigint click_id PK
        uuid session_id FK
        int partner_id FK
        bigint hotel_offer_id FK "nullable"
        bigint flight_offer_id FK "nullable"
        decimal price_at_click
        timestamp clicked_at
    }
```
## User Flow Steps
A visitor (optionally a USER) opens a session
In that session they run a hotel search or a flight search
Each search collects offers, and every offer comes from one partner
When the visitor clicks a deal, a redirect click is saved, and they are sent to the partner's site


------

# Use case: Search Hotels
 
**Actors:** Traveller (primary), Partner APIs (secondary).
**Trigger:** the traveller opens the Hotels tab and submits a search.
**Main flow:** enter destination, dates and guests, get ranked hotels with the cheapest partner price, filter or sort, open a hotel, click a deal, get redirected to the partner.
 
## A. Flow chart
 
```mermaid
flowchart TD
    A([Start: open Hotels tab]) --> B["Type destination"]
    B --> C["Autocomplete suggests cities, hotels, landmarks"]
    C --> D["Select destination"]
    D --> E["Pick check-in and check-out dates"]
    E --> F["Set rooms, adults, children and ages"]
    F --> G["Click Search"]
    G --> H{"Input valid?"}
    H -- No --> I["Show validation error"]
    I --> B
    H -- Yes --> J["Create SEARCH_SESSION if new, then HOTEL_SEARCH"]
    J --> K{"Results in cache for cache_key?"}
    K -- Yes --> R["Load cached results"]
    K -- No --> L["Send request to all active partners in parallel"]
    L --> M["Collect partner rates until complete or timeout"]
    M --> N["Map partner hotel codes to canonical hotels"]
    N --> O["Convert currency and remove duplicate offers"]
    O --> P["Save HOTEL_OFFERS and HOTEL_SEARCH_RESULTS"]
    P --> Q["Rank hotels"]
    Q --> R
    R --> S{"Any hotels found?"}
    S -- No --> T["Show no results, suggest other dates or nearby cities"]
    T --> E
    S -- Yes --> U["Display hotel list with cheapest price"]
    U --> V{"Apply filters or sort?"}
    V -- Yes --> W["Save HOTEL_SEARCH_FILTERS and re-rank"]
    W --> U
    V -- No --> X["Open hotel details"]
    X --> Y["Compare partner deals"]
    Y --> Z["Click a deal"]
    Z --> AA["Log REDIRECT_CLICK"]
    AA --> AB["Redirect to partner site"]
    AB --> AC([End])
```
 
## B. Sequence diagram
 
```mermaid
sequenceDiagram
    autonumber
    actor U as Traveller
    participant FE as Web App
    participant GW as API Gateway
    participant DS as Destination Service
    participant SS as Search Service
    participant CA as Redis Cache
    participant DB as Database
    participant PA as Partner Adapters
    participant PX as Partner APIs
    participant RK as Ranking Service
 
    U->>FE: Type destination
    FE->>GW: GET /destinations?q=cai
    GW->>DS: autocomplete(q)
    DS->>DB: Query cities, hotels
    DB-->>DS: Matches
    DS-->>FE: Suggestions
    U->>FE: Choose destination, dates, guests, click Search
 
    FE->>GW: POST /hotel-searches
    GW->>SS: createSearch(criteria)
    SS->>SS: Validate dates and guests
    alt Invalid input
        SS-->>FE: 400 validation errors
    else Valid input
        SS->>DB: Insert HOTEL_SEARCHES (PENDING)
        SS->>CA: Get results by cache_key
        alt Cache hit
            CA-->>SS: Cached results
            SS->>DB: Set status COMPLETE
        else Cache miss
            SS->>PA: fetchRates(criteria)
            par Partner A
                PA->>PX: Request rates A
                PX-->>PA: Rates A
            and Partner B
                PA->>PX: Request rates B
                PX-->>PA: Rates B
            and Partner N
                PA->>PX: Request rates N
                PX-->>PA: Rates N or timeout
            end
            PA-->>SS: Normalized offers
            SS->>DB: Map partner codes to hotels
            SS->>DB: Save HOTEL_OFFERS
            SS->>RK: rank(offers, user context)
            RK-->>SS: Ranked hotels
            SS->>DB: Save HOTEL_SEARCH_RESULTS
            SS->>CA: Store results with TTL
        end
        SS-->>FE: 202 hotel_search_id
    end
 
    loop Until status is COMPLETE
        FE->>GW: GET /hotel-searches/id/results
        GW->>SS: getResults(id, page)
        SS->>DB: Read results page
        DB-->>SS: Hotels and cheapest prices
        SS-->>FE: Results and status
    end
    FE-->>U: Show hotel list
 
    U->>FE: Apply filter or change sort
    FE->>GW: PATCH /hotel-searches/id/filters
    GW->>SS: applyFilters(id, filters)
    SS->>DB: Save HOTEL_SEARCH_FILTERS
    SS->>RK: Re-rank
    SS-->>FE: Updated results
 
    U->>FE: Click a deal
    FE->>GW: POST /redirects
    GW->>SS: trackClick(offer_id)
    SS->>DB: Insert REDIRECT_CLICKS
    SS-->>FE: Partner deeplink
    FE-->>U: Redirect to partner site
```
 
## C. Activity diagram
 
Mermaid has no native UML activity diagram, so this uses a state diagram with decision (`choice`) and parallel (`fork` / `join`) nodes, which gives the same activity semantics.
 
```mermaid
stateDiagram-v2
    direction TB
 
    state "Enter destination" as EnterDest
    state "Select dates" as SelectDates
    state "Select rooms and guests" as SelectGuests
    state "Validate input" as Validate
    state "Show validation error" as ShowError
    state "Create session and hotel search" as CreateSearch
    state "Load cached results" as LoadCache
    state "Call partner APIs" as CallPartners
    state "Partner A rates" as PartnerA
    state "Partner B rates" as PartnerB
    state "Partner N rates" as PartnerN
    state "Normalize and map hotels" as Normalize
    state "Convert currency and deduplicate" as Convert
    state "Save offers and rank hotels" as SaveRank
    state "Display results" as Display
    state "Show no results message" as NoResults
    state "Apply filters or sort" as Filter
    state "Open hotel details" as Details
    state "Compare partner deals" as Compare
    state "Log redirect click" as LogClick
    state "Redirect to partner" as Redirect
 
    state ValidChoice <<choice>>
    state CacheChoice <<choice>>
    state FoundChoice <<choice>>
    state NextChoice <<choice>>
    state ForkPartners <<fork>>
    state JoinPartners <<join>>
 
    [*] --> EnterDest
    EnterDest --> SelectDates
    SelectDates --> SelectGuests
    SelectGuests --> Validate
    Validate --> ValidChoice
    ValidChoice --> ShowError: invalid
    ShowError --> EnterDest
    ValidChoice --> CreateSearch: valid
    CreateSearch --> CacheChoice
    CacheChoice --> LoadCache: cache hit
    CacheChoice --> CallPartners: cache miss
    CallPartners --> ForkPartners
    ForkPartners --> PartnerA
    ForkPartners --> PartnerB
    ForkPartners --> PartnerN
    PartnerA --> JoinPartners
    PartnerB --> JoinPartners
    PartnerN --> JoinPartners
    JoinPartners --> Normalize
    Normalize --> Convert
    Convert --> SaveRank
    SaveRank --> FoundChoice
    LoadCache --> FoundChoice
    FoundChoice --> NoResults: no hotels
    NoResults --> SelectDates
    FoundChoice --> Display: hotels found
    Display --> NextChoice
    NextChoice --> Filter: refine
    Filter --> Display
    NextChoice --> Details: select hotel
    Details --> Compare
    Compare --> LogClick: click deal
    LogClick --> Redirect
    Redirect --> [*]
```
 
**Notes on the use case**
 
- Partner calls run **in parallel** with a timeout (for example 3 to 5 seconds per partner). The user sees results as soon as the first partners answer, and the list fills in via polling or streaming. This is why `HOTEL_SEARCHES.status` has a `PARTIAL` state.
- The **cache key** is a hash of destination, dates, occupancy and currency. Identical searches within a few minutes reuse results and skip partner calls.
- Click-out logging happens **before** the redirect so no click is lost, and `tracking_id` lets partners match conversions back to `REDIRECT_CLICKS`.












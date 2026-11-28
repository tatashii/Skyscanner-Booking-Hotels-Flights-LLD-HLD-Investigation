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

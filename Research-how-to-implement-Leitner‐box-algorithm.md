## Research Question / Topic

How do we practically implement the Leitner-box algorithm? What data do we need? How do we design our database?

## Goals

- Knowing how the Leitner-box algorithm works
- What data needs to tracked

## Findings / Notes

### 1. Introduction

The Leitner-box algorithm is a simple yet effective spaced repetition system for long-term retention. Cards are organized into boxes representing increasing review intervals. Correct answers move a card up a box, while incorrect answers move it back to the first box. This ensures cards are reviewed more frequently when they are difficult and less frequently when they are easier.  

### 2. Database Design

Relevant tables (See ERD):
- CardProgress (Per user-card)
- CardInteraction (history / analytics)
- StudySession

### 3. Card Review Flow

1. Backend queries `CardProgress` for cards where `nextreviewdate <= NOW()`
2. Frontend displays the card to the user
3. User gets the card correct/incorrect
4. Backend updates `CardProgress`:
- Correct => `boxnumber++` (capped at max box), calculate `nextreviewdate` from box interval, update streak, increment correct count
- Incorrect => `boxnumber = 1`, calculate `nextreviewdate` for first box, reset streak, increment incorrect count
5. Insert a row in `CardInteraction` with detailed info for analytics (`intervalbefore/after`, `dueatbefore/after`, response time, mode)

### 4. Leitner Box Configuration
- Maximum box number: 5 boxes
- Box intervals: Define intervals per box to space reviews for long-term retention, inspired by Spaced Repetition research:

| Box | Interval | Reasoning |
|-----|----------|-----------|
| 1   | 1 day    | Difficult/new cards reviewed soon |
| 2   | 3 days   | Slightly easier, short-term retention |
| 3   | 7 days   | Medium-term retention, spacing effect |
| 4   | 14 days  | Longer-term retention, spacing strengthens memory |
| 5   | 30 days  | Rarely seen, retained mostly for mastery |


> Intervals can be adjusted and stored in a config file (JSON or mapping dictionary) for easy tuning. This is simpler than hardcoding and allows rapid experimentation.

### 5. Services & Extras
- Backend service for review updates: Centralizes box logic and updates ´CardProgress´ & ´CardInteraction´
- Box interval mapping file
- Analytics / reporting service: Aggregates `CardInteraction` for progress tracking, streaks, box distribution

### 6. Summary
- ´CardProgress´ tracks the current state for each user-card for fast due-card queries
- ´CardInteraction´ logs all historical reviews for analytics and research
- Box intervals enforce spaced repetition, improving long-term retention
- A mapping file for box intervals keeps the system flexible and tunable
- Frontend handles card display and user input; backend enforces Leitner logic
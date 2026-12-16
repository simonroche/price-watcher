# price-watcher Specification

## Purpose

Watches product pages on a schedule and notifies Simon in Telegram when a target price is reached, an item restocks, or a price drops further, while keeping alert noise near zero.

## Requirements

### Requirement: Scheduled watch checks
The system SHALL check every watchlist row on a 2-hour schedule from a single runner, and SHALL NOT check rows whose status is `paused`.

#### Scenario: All active rows checked
- **WHEN** a scheduled run starts
- **THEN** every row with status `active` is fetched, parsed, and its state updated with a `price_history` record on success

#### Scenario: Paused rows ignored
- **WHEN** a row has status `paused`
- **THEN** no fetch, state change, or history record occurs for that row

### Requirement: Target-price hit alert
The system SHALL alert when a row's observed price first satisfies its target (crossing it, or already satisfying it on the first-ever check), and SHALL NOT re-alert while the condition persists unchanged.

#### Scenario: Price crosses target
- **WHEN** a row's previously recorded price was above target and the new observed price is at or below target
- **THEN** exactly one hit alert is sent

#### Scenario: Already at target on first check
- **WHEN** a newly added row is observed at or below its target on its first check
- **THEN** a hit alert is sent

#### Scenario: Condition persists without re-alert
- **WHEN** the next check observes the price still at or below target with no further drop
- **THEN** no new alert is sent

### Requirement: Restock alert independent of target
The system SHALL alert on restock when a row previously recorded as unavailable (`not_found` or `blocked`) is observed with a price and an in-stock availability signal, regardless of whether that price satisfies the target.

#### Scenario: Item returns to stock
- **WHEN** a row's previous check recorded it unavailable and the new check observes a price with an available signal
- **THEN** a restock alert is sent even if the price is above target

#### Scenario: Newly added in-stock item
- **WHEN** a row is added while the product is in stock
- **THEN** no restock alert is sent for being stocked

### Requirement: Further-drop alert
The system SHALL alert on each further price decrease observed while a row is already at or below its target.

#### Scenario: Price drops below the alerted level
- **WHEN** a row previously alerted as a hit and the new observed price is strictly lower
- **THEN** a further-drop alert is sent

### Requirement: Alert deduplication
The system SHALL send no alert when a check produces no state transition (unchanged availability, unchanged or rising price above target), and SHALL throttle reminder alerts to at most one per day per row.

#### Scenario: No transition
- **WHEN** a check observes the same price and availability as the previous check
- **THEN** no alert is sent

### Requirement: Dead-row reminder
The system SHALL alert after a row accumulates 18 consecutive failed checks, and SHALL then send at most one reminder alert per calendar day until the row records a successful check, which SHALL reset the failure counter.

#### Scenario: Failure threshold reached
- **WHEN** a row's consecutive failed checks reach 18
- **THEN** one dead-row alert is sent

#### Scenario: Reminder throttling
- **WHEN** a dead row keeps failing and a reminder was already sent within the current day
- **THEN** no additional reminder is sent that day

#### Scenario: Recovery resets counting
- **WHEN** a row is successfully parsed after failures
- **THEN** the failure counter resets to zero

### Requirement: Two-signal failure classification
The system SHALL classify each check using both a price signal and an availability signal, writing `not_found` only when the product is indicated as gone, `parse_error` when the page was reachable but signals are missing or inconsistent, and `blocked` when the request itself was rejected.

#### Scenario: Sold out
- **WHEN** the page is reachable and the availability signal indicates the product is unavailable
- **THEN** the row status becomes `not_found`

#### Scenario: Selector rot
- **WHEN** the page is reachable but the price signal finds nothing while the availability signal still parses
- **THEN** the row status becomes `parse_error`, not `not_found`

#### Scenario: Request blocked
- **WHEN** the fetch is rejected (for example HTTP 403 or 503 or a captcha page)
- **THEN** the row status becomes `blocked`

### Requirement: Config from version control
The system SHALL obtain per-store parse configuration from a version-controlled file fetched at the start of each run, SHALL skip rows whose store has no configuration entry, and SHALL abort a run without modifying any rows when the configuration cannot be fetched.

#### Scenario: Unknown store
- **WHEN** a row's store has no entry in the parse configuration
- **THEN** the row is skipped unchanged and the omission is surfaced to Nod for adding configuration

#### Scenario: Config fetch failure aborts run
- **WHEN** the parse configuration cannot be fetched at run start
- **THEN** the run stops without fetching, classifying, or writing any row, so a config problem is never mistaken for a sold-out product

### Requirement: On-demand checks
The system SHALL let Nod trigger an immediate check of a row that uses the same parse rules and row writes as scheduled checks, SHALL record success as updated `current_price`, `status`, `last_checked`, a reset failure counter, and an appended `price_history` record, SHALL never modify the alert throttle timestamp, and SHALL report the outcome in chat including any would-have-alerted transition.

#### Scenario: Successful on-demand check
- **WHEN** Nod checks a row and the parse succeeds
- **THEN** price, status, check time, reset failure count, and a history record are written, and the result is reported in chat

#### Scenario: Would-have-alerted reported but no alert sent
- **WHEN** an on-demand check produces a state transition that would trigger an alert
- **THEN** Nod reports the would-have-alerted outcome in chat and no Telegram alert is sent from the on-demand check

#### Scenario: On-demand check blocked
- **WHEN** Nod cannot retrieve a parseable page
- **THEN** only the row status and failure counter update, and Nod tells Simon the check was blocked

### Requirement: Price history retention
The system SHALL append a `price_history` record for every successful check and SHALL retain history records when their watchlist row is removed.

#### Scenario: Row removed
- **WHEN** a row is removed from the watchlist
- **THEN** its existing history records remain queryable

### Requirement: Alert message content
The system SHALL include in every alert the watch name, product URL, observed price, store, and the reason for the alert.

#### Scenario: Hit alert content
- **WHEN** a hit alert is sent
- **THEN** the message contains the watch name, URL, observed price versus the target, the store, and the reason

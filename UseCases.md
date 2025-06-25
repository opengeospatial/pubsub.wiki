# Overview

This page describes use cases to help identify requirements for OGC API Publish-Subscribe workflow standard development.

# Discovery metadata updates

Name: Tom Kralidis (for Matthias Mohr)

Date: 2025-01-21

Related issues (if any):
- https://github.com/opengeospatial/ogcapi-records/issues/111

## User story
As an OGC API - Records client, I want to be notified of new/updated/deleted records, so that I can assess changes/updates without having to query the server periodically.

## Acceptance criteria
<!-- provide 1..n acceptance criteria to help further understand the requirement -->
- [ ] server is able to provide description of Pub/Sub capabilities
- [ ] client is able to subscribe to a well known topic
- [ ] client is able to parse a well known message payload

# Client side filtering

Name: Tom Kralidis

Date: 2025-01-21

Related issues (if any):
- TBD

## User story
As a broker client, I want to be able to filter message payloads (when not possible via a topic structure), so that I can process / action only payloads matching a given criteria.

## Acceptance criteria
<!-- provide 1..n acceptance criteria to help further understand the requirement -->
- [ ] server is able to provide description of Pub/Sub capabilities
- [ ] server is able to advertise supported filters within message payload structure
- [ ] client is able to parse/filter a well known message payload

# Data delivery

Name: Stefan Schliebner 

Date: 2025-06-25

Related issues (if any):
- TBD

## User story
As data producer, I want to be able to provide a data delivery service via a subscription, so that users can receive custom data delivery by a push mechanism.  This includes allowing a user to define a set of parameters
- area of interest
- feature(s) of choice
- rhythm/cadence of delivery (weekly, monthly)
- additional parameters as required (format, compression)
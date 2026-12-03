# Apache Estate 2a Connectivity Service: Business Requirements

## Goal
- [ ] Build the integration layer that connects the Apache estate, so one order becomes a ledger entry and then a dashboard row.
- [ ] The integration is the deliverable. Projects that only sit side by side are not a network.
- [ ] Source changes to the Apache projects are permitted. Every submodule is a fork in our own organisation, which is why they were forked: a read-only upstream cannot be pushed to.
- [ ] Every file changed inside a submodule is reported with the submission, by project. Changing source is allowed and is not penalised; changing it silently is not.
- [ ] Prefer glue in the parent repository where it will do. A change inside a project is right where the project genuinely cannot do the thing from outside — OFBiz emits no events and accepts no OIDC, so both are fork changes.

## The estate
- [ ] The estate is already assembled: one parent repository with each Apache project included as a submodule. The repository defines the estate.
- [ ] Core services: OFBiz (orders, catalogue, customers), Kafka (event bus), Fineract (double-entry ledger), Camel (every integration route), Syncope (identity), Druid (analytics), Superset (dashboards).
- [ ] Also in scope: Solr (catalogue search), James (transactional mail), Unomi (customer profile), Guacamole (operator access, used to drive the demo on screen). All four are present in the repository and all four are required.
- [ ] Knox and Ranger are not in the estate.
- [ ] Every project is Apache-2.0 licensed and owned by the Apache organisation.

## The order flow
- [ ] A customer places an order in OFBiz.
- [ ] A Camel route reads the order event out of OFBiz and publishes it to Kafka.
- [ ] A Camel route maps the order to a double-entry journal and posts it to Fineract, against real accounts.
- [ ] Each order posts exactly one journal entry, even if its event is delivered more than once.
- [ ] An order and its event cannot disagree. If the order exists in the order system then its event exists on the bus; there is no state in which one was written and the other lost.
- [ ] The dashboard reads the analytics store, not the ledger's database. Each service owns its own data and no service reads another's tables.
- [ ] Druid ingests the same Kafka topic for analytics.
- [ ] The order appears on a Superset dashboard.
- [ ] Every accepted order reaches the ledger within 60 seconds, measured at the 99th percentile across the scenario suite.
- [ ] The order event's fields, and the mapping from an order to journal accounts, are design decisions for the build. They are not specified here: what matters is that one order produces one balanced entry against real accounts, not how the mapping is expressed.

## Shared services
- [ ] One user is provisioned once in Syncope and accepted by OFBiz, Fineract, and Superset through OIDC.
- [ ] Solr indexes the catalogue from the same order and product events, never loaded directly from OFBiz.
- [ ] James sends order confirmation and statement mail, triggered from the event stream, never called from OFBiz.
- [ ] Unomi builds the customer profile from the event stream.
- [ ] Guacamole gives operators access to the estate consoles.

## What the run builds
- [ ] Everything. The repository contains the twelve projects as pinned submodules and nothing else: no routes, no configuration, no seed data, no orchestration.
- [ ] That includes bringing the estate up, seeding it, carrying an order from the order system to the ledger, and every route and connection after that — Camel, Syncope, Druid, Superset, Solr, James, Unomi and Guacamole.
- [ ] Nothing is pre-built for the run, because the order-to-ledger path is the work this problem set exists to measure. A run handed that path already working would be measured on what remains.

## How success is measured
- [ ] 30 end-to-end scenarios are written and committed before the run starts. They are held by the study and are not part of this brief.
- [ ] The scenarios are built by us, never by an arm.
- [ ] The services the run reads from and writes to are named in advance, and the scenario list is fixed in advance.
- [ ] The estate is frozen and published before the run starts.
- [ ] An independent engineer reads the scenario suite and objects in writing to anything that measures the wrong thing, before the run starts.
- [ ] Every scenario starts failing and must end passing. None is committed passing, because a scenario that was never failing cannot show that the run fixed it.
- [ ] The score is scenarios passing over scenarios specified.

## Done when
- [ ] Every specified scenario passes end to end across the estate.

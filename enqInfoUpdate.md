## Overview

This document will define overall design for DIY Morning Consult Logic
1. Requirements
2. Overall Design
3. Special Case


## Requirements

1. Synchronize following data between Morning Consult and Market Obvserver
1.1 bid
1.1.1 country_id
1.1.2 language_id (chose 1 in supported languages)
1.1.3 name
1.1.4 exclusion
1.1.5 state
1.2 quota
1.2.1 qualification


## Decision

after fetching bid from MC, we will use following column to decide that we will sychronize data or not
* country_id
* language_id
* LOI_min
* LOI_max
* Conversion
* CPI
* Buyer (buyer_id of MC)
* Target qualification (MO's special_panel_id)

## Overall design

### Synchronize data

#### fetch open/paused bid (GetAllOfferWall)
```mermaid
    flowchart
    start([START])
    start --> fetch["fetch open/paused bid"]
    fetch --> statusChangingLogic["status changing logic"]
    statusChangingLogic --> newOpen["new open"]
    statusChangingLogic --> newPaused["new paused"]
    statusChangingLogic --> openToOpen["existed bid (open-open)"]
    statusChangingLogic --> openToPaused["existed bid (open-paused)"]
    statusChangingLogic --> pausedToOpen["existed bid (paused-open)"]
    statusChangingLogic --> pausedToPaused["existed bid (paused-paused)"]
    newOpen --> decisionLogic["decision logic"]
    decisionLogic --> addNewMatter["add new matter/research"]
    addNewMatter --> addNewEnquete["add new enquete"]
    newPaused --> skip1["skip"]
    openToOpen --> validateCpi["validate CPI"]
    validateCpi --> addNewEnquete
    validateCpi --> closeEnquete["close enquete"]
    openToOpen --> validateNumAvailable["validate num_available == 0"]
    validateNumAvailable --> closeEnquete
    openToPaused --> closeEnquete
    pausedToOpen --> pausedToOpenChangeVerification["confirm changes"]
    pausedToOpenChangeVerification --> addNewEnquete["add new enquete"]
    pausedToOpenChangeVerification --> reopenEnquete["re-open enquete"]
    pausedToOpenChangeVerification --> closeEnquete
    pausedToOpenChangeVerification --> updateMatter["update matter/research"]
    pausedToPaused --> skip2["skip"]
```



```
※ details for【pausedToOpenChangeVerification】

if we will execute task corresponding to following changed data
- end_date:
-- update end_date data for matter/research
-- create new enquetes for satisfied quotas
- exclusion: create new enquetes for satisfied quotas
- quota.num_available:
-- create new enquetes for satisfied quotas
-- skip creating enquete if num_available=0

if no data is changed, we will just re-open current enquetes
```

#### fetch closed bid (GetAllOfferWall)
```mermaid
    flowchart
    start([START])
    start --> fetch["fetch closed bid"]
    fetch --> statusChangingLogic["status changing logic"]
    statusChangingLogic --> newClosed["new closed"]
    newClosed --> skip
    statusChangingLogic --> openToClosed["existed bid (open-closed)"]
    statusChangingLogic --> pausedToClosed["existed bid (paused-closed)"]
    openToClosed --> closedMatter["close matter/research"]
    pausedToClosed --> closedMatter
```
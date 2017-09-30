# Schema

## Events

- id **int**
- created **timstamp**
- duration **int**
- name **text**
- rsvp_limit **int**
- time **timestamp**
- venue_id **int**
- fee_amount **float**
- fee_currency **text**

## Attendees

- event_id **int**
- member_id **int**
- waitlisted **bool**
- *(PK)* [event_id, member_id]
- *(index)* member_id

## Members

- id **int**
- name **text**
- thumbnail_url **url** 
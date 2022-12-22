## Classes
### ERD
```mermaid
erDiagram
 User {
    int id
    bool administrator
    bool allow_alter_others
    bool allow_edits
    bool booking_change_emails
    bool confirmation_email_sent
    string email
    bool email_confirmed
    bool email_message
    bool email_preferences
    int group_id
    int id
    string last_login
    bool member_details_private
    string name
    string username
 }

 Group {
    bool aviation_related
    int default_time_slots
    bool default_user_name_bookings
    string description
    int first_day_of_week
    string groupname
    int id
    string last_update_num
    string location
    bool on_hold
    string primary_resource_description
    string redact_booking_text
    string service_until
    string timezone
 }

 Session {
    int group_id
    string id
    string last_login
    int user_id
}

BookedTimeSlot {
    string booking_date
    int group_id
    int id
    int time_slot_id
}

Resource {
    string description
    int group_id
    int id
    bool primary_flag
    bool redact_booking_text
    int sequence_num
    string symbol
}

Booking {
    string block_uuid
    int booked_by_user_id
    int booked_time_slot_id
    string booked_when
    string description
    int id
    int primary_booking_id
    int resource_id
    int_arr secondary_bookings
}

TimeSlot {
    int day_of_week
    string description
    int group_id
    int id
    bool prime
    int sequence_num
}

BookingRequest {
    int resource_id
    string description
    int booked_time_slot_id
    int booked_by_user_id
    string booked_when
    int_arr secondary_resource_ids
    bool ical
}

BookingTimeSlotRequest{
  int time_slot_id
  string booking_date
}



TimeSlot }|--|| Group : group_id
User }|--|| Group: group_id
Session }|--|| Group: group_id
Resource }|--|| Group: group_id
BookedTimeSlot }|--|| Group: group_id
Session ||--|| User: user_id
Booking ||--|| Booking: primary_booking_id
Booking }|--|| User: booked_by_user_id
Booking ||--|| TimeSlot: booked_time_slot_id
Booking }|--|| Resource: resource_id
BookedTimeSlot ||--|| TimeSlot: time_slot_id
BookingRequest ||--|| Resource: resource_id
BookingRequest ||--|| TimeSlot: booked_time_slot_id
BookingRequest ||--|| User: booked_by_user_id
BookingRequest ||--|{ Resource: secondary_resource_ids
BookingTimeSlotRequest||--|| TimeSlot: time_slot_id
```

### Examples
```
User: {
    "administrator": true, 
    "allow_alter_others": true, 
    "allow_edits": true, 
    "booking_change_emails": false, 
    "confirmation_email_sent": false, 
    "email": "admin@domain.com", 
    "email_confirmed": false, 
    "email_messages": false, 
    "email_preferences": true, 
    "group_id": 19618, 
    "id": 359235, 
    "last_login": "2007-12-20 03:49:00", 
    "member_details_private": false, 
    "name": "Demo Administrator", 
    "username": "ADMIN"
}

Group: {
    "aviation_related": true,
    "default_time_slots": 1,
    "default_user_name_bookings": false,
    "description": "ACME Flying Group",
    "first_day_of_week": 2,
    "groupname": "DEMO",
    "id": 19618,
    "last_update_num": "a0fe0a8b-807f-11ed-ad6c-02ba0a6da3c0",
    "location": "North America",
    "on_hold": false,
    "primary_resource_description": "Aircraft",
    "redact_booking_text": "Reserved",
    "service_until": "2035-01-01",
    "timezone": "Europe/London"
}

Session: {
		"group_id": 19618,
		"id": "78146407-af0e-4a6e-a5b1-3a4e6119b210",
		"last_login": "2022-12-20 07:32:17",
		"user_id": 360847
}

BookedTimeSlot: {
    "booking_date": "2022-12-11",
    "group_id": 19618,
    "id": 7810483,
    "time_slot_id": 759175
}

Booking {
    "block_uuid": null,
    "booked_by_user_id": 360847,
    "booked_time_slot_id": 7816085,
    "booked_when": "2022-12-20 00:00:00",
    "description": "Let's say booking",
    "id": 11775485,
    "primary_booking_id": null,
    "resource_id": 77787,
    "secondary_bookings": []
}

Resource: {
    "description": "Cessna 172",
    "group_id": 19618,
    "id": 77787,
    "primary_flag": true,
    "redact_booking_text": false,
    "sequence_num": 1,
    "symbol": "none"
}

TimeSlot: {
    "day_of_week": 2,
    "description": "9am - 2pm",
    "group_id": 19618,
    "id": 759160,
    "prime": false,
    "sequence_num": 1
}

BookingRequest{
    "resource_id":77791,
    "description":"talas",
    "booked_time_slot_id":7816428,
    "booked_by_user_id":360847,
    "booked_when":"2022-12-21",
    "secondary_resource_ids":[],
    "ical":false
}

BookingTimeSlotRequest{
  "time_slot_id": 759170,
  "booking_date": "2022-12-03"
}


Error {
    "error": "Forbiden"
}

Login {
   "groupname": "test",
   "password": "test",
   "username": "test"
}

```

## Endpoints
### GET /sessions
#### Request
(none)
#### Response
```
Session | Error
```

### GET /groups
#### Request
(none)
### Response
```json
{
    "groups": []Group
}
```

### GET /time_slots
#### Request
(none)
#### Response
```json
{
    "time_slots": []TimeSlot
}
```

### GET /resources
#### Request
(none)
#### Response
```json
{
  "resources": []Resource  
}
```

### GET /users
#### Request
(none)
#### Response
```json
{
    "users": []User
}
```

### GET /groups
#### Request
(none)
#### Response
```json
{
    "groups": []Group
}
```

### GET /booked_time_slots/week/\<YYYY>/\<MM>/\<DD>
#### Request
(none)
#### Response
```json
{
    "booked_time_slots": []BookedTimeSlot
}
```
### GET /bookings/week/\<YYYY>/\<MM>/\<DD>
#### Request
(none)
#### Response
```json
{
    "bookings": []Booking
}
```

### POST /booked_time_slots
#### Request
```
BookingTimeSlot
```
#### Response
```
BookedTimeSlot
```

### POST /bookings
#### Request
```
BookingRequest
```
#### Response
```
Booking
```

### POST /sessions
#### Request
```json
{
    "groupname": "GROUP",
    "password": "LOGIN",
    "username": "PASSWORD"
}
```
#### Response
```
Session | Error
```
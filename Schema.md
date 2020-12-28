# RideBuddies Schema
Database Used MongoDB

# User Schema
| Properties | Type  | additional detail|
|------------|-------|---------------------------|
| username   | String| required trim,minLength:3 |
| email      | String| required                  |
| password   | String| required                  |

# Rides Schema
| Properties  | Type   |additional detail         |
|-------------|--------|--------------------------|
| host_email  | String | required                 |
| seats       | Number | required                 |
| group_Name  | String | required                 |
| pickup      | String | required                 |
| lat         | Number | required                 |
| lng         | Number | required                 |
| location    | String | required                 |
| date        | Date   | required                 |
| time        | String | required                 |
| passenger   | Array  | Array of passengerSchema |

# Passenger Schema 
| Properties      | Type   | additional detail|
|-----------------|--------|------------------|
| passenger_name  | String | required         |
| passenger_email | String | required         |


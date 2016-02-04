This will be the underlying item management that this and other apps can interact with

#####Items
- id
- name
- type
- reservations

#####Types
- id
- name

#####Apps
- id
- name
- permissions

#####Permissions
- id
- type
- read?
- write?

#####Reservations
- id
- dates
- app
- item

list_items(type) -> items{reservations}
- lists all items with their reservations for the given type

list_available(type,dates) -> items{reservations}
- list all items w/out reservations between given dates

create_reservation(type,dates) -> reservation
- create a reservation for the given type and dates

cancel_reservation(reservation_id) -> success
- delete a specific reservation
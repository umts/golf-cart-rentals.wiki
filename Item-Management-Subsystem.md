This will be the underlying item management that this and other apps can interact with

#####Items
- id
- type
- reservations

#####Types
- id
- name

#####Apps
- id
- name
- type_accesses
- permissions

#####TypeAccesses
- id
- type
- read?
- write?

#####Permissions
- id
- controller
- action
- id_field

#####Reservations
- id
- dates
- app
- item

***

#####list_items(type_id) -> items{reservations}
- lists all items with their reservations for the given type

#####list_available(type_id,start_date,end_date) -> items{reservations}
- list all items w/out reservations between given dates

#####create_reservation(type_id,start_date,end_date) -> reservation
- create a reservation for the given type and dates

#####get_reservation(reservation_id) -> reservation
- return a specific reservation

#####cancel_reservation(reservation_id) -> success
- delete a specific reservation
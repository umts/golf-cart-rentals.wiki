RentableItem
- name
- active
- rentable_type
- reservations
- in_use

RentableType
- name
- current_rate
- responsibilities

Reservation
- reservation_status
- date
- user
- rentable_item
- amount_due

ReservationStatus (reserved, checked out, checked in)
- name
- description

User
- name
- phone
- email
- spire
- department
- groups

Department
- name
- users
- rentable_types

Group
- name
- permissions

Permission
- controller
- action
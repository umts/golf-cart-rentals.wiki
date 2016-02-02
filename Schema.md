#####RentableItem
- name
- active
- rentable_type
- reservations
- in_use

#####RentableType
- name
- current_rate
- responsibilities

#####Reservation
- reservation_status
- start_date
- end_date
- user
- rentable_item
- fee_schedule
- incurred_incidentals

#####FeeSchedule
- base_amount
- amount_per_day

#####IncidentalType
- description
- base
- modifier_amount
- modifier_description

#####IncurredIncidental
- reservation
- incidental_type
- times_modified
- extra_fee
- notes

#####ReservationStatus (reserved, checked out, checked in, maintenance)
- name
- description

#####User
- name
- phone
- email
- spire
- department
- groups
- department_head?

#####Department
- name
- users
- rentable_types

#####Group
- name
- permissions

#####Permission
- controller
- action
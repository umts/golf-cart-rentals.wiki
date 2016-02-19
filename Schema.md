#####Rental
- rental_status
- checked_out_datetime
- checked_in_datetime
- user
- fee_schedule
- incurred_incidentals

#####FeeSchedule
- base_amount
- amount_per_day

#####IncidentalType
- name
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

#####ReservationStatus (reserved, checked_out, checked_in, inspected, available)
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

#####Group
- name
- permissions

#####Permission
- controller
- action

#####ItemType
- name
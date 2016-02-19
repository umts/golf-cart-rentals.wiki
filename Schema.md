#####Rental
- reservation_id
  - from API, might change or include other fields from API. will be fleshed out after incorporating API from transit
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
- rental_uid
- incidental_type
- times_modified
- notes
- document

#####FinancialTransaction
- rental_uid
- transaction_type
- amount (calculated from fee_schedule or incidental_type)
- adjustment (used to increase/decrease amount without editing it or deleting the transaction)
- note

#####TransactionType (rental_fee, incidental, adjustment, payment)
- uid
- name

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
- item_type_id
  - from API, might change or include other fields from API. will be fleshed out after incorporating API from transit
- name

#####Receipt
- TBD

#####Invoice
- TBD
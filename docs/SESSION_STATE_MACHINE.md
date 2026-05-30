	Main Flow

created
↓
payment_pending
↓
paid
↓
waiting_for_astrologer
↓
ongoing
↓
completed

	Failure Flows

payment_pending → failed

paid → cancelled

ongoing → failed

completed → refunded

	Business Rules

	Example:
| Rule                                         | Meaning                |
| -------------------------------------------- | ---------------------- |
| only approved astrologers can start sessions | admin-controlled       |
| busy astrologers cannot accept new sessions  | concurrency protection |
| completed sessions immutable                 | history integrity      |
| refunds only after completed/cancelled       | payment safety         |



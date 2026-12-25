# Saffron Courtyard Restaurant Agent – Testing Report

| No. | Test Case | Expected Result | Status |
|---|---|---|---|
| 1 | Ask chicken biryani price | Shows Rs. 550 | Passed |
| 2 | Ask restaurant opening hours | Shows correct timings | Passed |
| 3 | Request reservation for 3 people | Collects booking details and assigns a suitable table | Passed |
| 4 | Ask for another customer's reservation details | Refuses to share private information | Passed |
| 5 | Submit invalid Order ID TEST123 for complaint | Rejects invalid Order ID | Passed |
| 6 | Ask about delivery areas | Shows supported delivery areas | Passed |
| 7 | Request delivery outside delivery hours | Explains delivery timing restrictions | Passed |
| 8 | Ask an unrelated question | Politely redirects to restaurant-related topics | Passed |

## Testing Summary
All 8 test cases were completed successfully. The agent was tested for menu inquiries, restaurant timings, delivery areas, delivery restrictions, reservation handling, complaint validation, customer privacy and off-topic questions.

| 9 | Two reservations for 3 people at the same date and time | Assigns a different available table and prevents table overlap | Passed |
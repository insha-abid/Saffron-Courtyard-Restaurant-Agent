
# System Architecture

```text
          Customer
              |
              v
        Chat Interface
              |
              v
       n8n AI Restaurant Agent
              |
       -------------------
       |        |        |
       v        v        v
   Knowledge  Orders  Reservations
     Base     Handling  Handling
       |        |        |
       v        v        v
   Menu &    Order    Booking
   Policies   Records   Records
              |
              v
        Complaints
```

## Description
The customer interacts with the AI Restaurant Agent through a chat interface. The n8n agent uses the restaurant Knowledge Base to answer questions and handles food orders, reservations and complaints.
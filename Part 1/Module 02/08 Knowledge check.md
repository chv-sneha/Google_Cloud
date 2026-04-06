# Knowledge Check – Notes
---

## Question 1

**Which storage class is designed for long-term storage, has a 365-day minimum storage agreement, and offers a lower storage price compared to other storage types?**

### Options
- Standard Storage  
- Nearline Storage  
- Coldline Storage  
- **Archive Storage**

### Correct Answer
✅ **Archive Storage**

### Justification
Archive Storage in Google Cloud is specifically designed for **long-term data retention** where the data is rarely accessed.

Key characteristics:
- **Minimum storage duration:** 365 days
- **Lowest storage cost** among Cloud Storage classes
- Intended for **archival data, backups, and compliance records**
- Retrieval time is higher compared to other storage classes

Because of its **365-day minimum storage requirement and the lowest storage price**, Archive Storage fits the description in the question.

---

## Question 2

**Which serverless option is based on developing and executing small snippets of code?**

### Options
- Dataflow  
- BigQuery  
- **Cloud Run functions**  
- Cloud Run  

### Correct Answer
✅ **Cloud Run functions**

### Justification
Cloud Run functions is a **serverless compute service** that allows developers to write **small pieces of code (functions)** that execute in response to events.

Key characteristics:
- Developers deploy **individual functions instead of full applications**
- Code runs **automatically when triggered by events** (HTTP requests, database updates, Pub/Sub messages, etc.)
- Infrastructure management is handled automatically by Google Cloud
- Ideal for **lightweight, event-driven workloads**

Other options are not suitable because:
- **Dataflow** → Used for stream and batch data processing pipelines  
- **BigQuery** → Used for large-scale data analytics and SQL queries  
- **Cloud Run** → Runs full containerized applications, not just small code snippets

Therefore, **Cloud Run functions** is the correct answer.

---

# Summary

| Question | Correct Answer |
|--------|----------------|
| Long-term low-cost storage (365-day minimum) | Archive Storage |
| Serverless execution of small code snippets | Cloud Run functions |

---
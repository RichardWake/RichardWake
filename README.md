![RichardWake — Data Analytics · Python · SQL · Automation](./assets/after-hours.jpg)

## Hi, I’m Alexander

I work in digital audit. I use Python and SQL to trace IT spending, match service requests to equipment, and turn PDF tables into data I can check.

One question I always ask before trusting a report is **what got left out?**

<details>
<summary>Try a small example · When row counts lie</summary>

A PDF has three line items. The parser returns three rows. Did it capture everything?

```sql
WITH source_items(id) AS (VALUES (101), (102), (103)),
     parsed_items(id) AS (VALUES (101), (101), (103))
SELECT id, count(p.id) AS copies
FROM source_items AS s
LEFT JOIN parsed_items AS p USING (id)
GROUP BY id
HAVING count(p.id) <> 1
ORDER BY id;
```

Item **101** appears twice. Item **102** is missing. Both datasets have three rows, so a count alone would have passed.

</details>

### On my workbench

- **Document processing** — I use PyMuPDF and pdfplumber to extract tables, then reconcile the results with pandas.
- **IT spending** — I run PostgreSQL in Docker and use SQL to compare costs across equipment categories.
- **Local AI** — I experiment with Qwen in LM Studio to explain results that Python has already calculated.

---

*After hours, I play guitar and piano.*

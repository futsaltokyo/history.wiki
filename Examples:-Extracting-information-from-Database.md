# Extracting information For Classification

We are trying to put out some potential features (e.g., day of the week, month, venue of event, etc) as well as labeling the result (attendance)

> Note: because the current database is imported from Meetup's RSVP list, this means that we are looking at members who RSVP'ed at least once in one of these events. In other words, we are unable to predict for users who have never RSVP'ed.

## Example SQL

```SQL
CREATE VIEW attendance AS (
SELECT
    m.id AS member_id,
    e.venue_id AS venue_id,
    EXTRACT('DOW' FROM e.started) AS day_of_week,
    EXTRACT('DAY' FROM e.started) as date,
    EXTRACT('MONTH' FROM e.started) AS month,
    (EXISTS (SELECT * FROM attendees a WHERE a.member_id = m.id AND a.event_id = e.id))::INTEGER AS attendance  -- label
FROM
    members m
CROSS JOIN
    events e
ORDER BY member_id, venue_id, month, date
);

SELECT * FROM attendance;
```

In the above, we set the desired query as a view for convenience / reuse;

## Exporting SQL results to CSV

With PostgreSQL, copying the SQL results into a CSV is easy!

```
COPY (SELECT * FROM attendance) TO `/anywhere/you/like.csv` DELIMITER ',' CSV HEADER;
```

Alternatively, the awesome [Postico application (for Mac)](https://eggerapps.at/postico/) is highly recommended for such tasks!

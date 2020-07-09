You can request events from the api in various ways.

### Event by id

`'/api/v1/eventByID/:id'`

### Get next event in the calendar

`/api/v1/nextEvent`

### Get event around date
Returns an array of events from around the passed date, plus or minus five days

`/api/v1/aroundDate/:date`

### Get Events by Organiser

`/api/v1/allEventsByOrganiser/:id`

### Get next event by Organiser

`/api/v1/nextEventByOrganiser/:id`

### Get event by organiser and date

Returns an array of events for an organiser for the month extracted from the date provided.

`/api/v1/eventByOrganiserAndDate/:id/:date`

### Get event in date period

`/api/v1/eventInDatePeriod/:start/:end`
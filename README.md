# College Academic Calendar Generator

Create a date-by-date semester calendar with configurable weekly off days, holidays, scheduled activities and faculty responsibility.

## Run
Open `index.html` in a browser. Enter the start and end dates, weekly non-teaching days, and entries in the formats shown. Use the sample to explore the workflow. Print the generated calendar or download CSV to edit in a spreadsheet.

## Tests
Run `npm test` with Node.js. No external dependencies.

## Limitations
This is a planning tool, not an official calendar or attendance calculation. Public holidays are not automatically retrieved; enter confirmed institutional dates. Potential teaching days do not automatically exclude examination dates. Any activities on non-teaching days are flagged. Data is not persisted across page reloads.

## Contributing
Suggest changes with example calendars and expected output, and add tests for date handling and conflict rules. MIT license is proposed in LICENSE.

Initial v0.1.0 prototype; no claim of adoption or external validation.

# Varemerke (Trademark)

The form's Swagger page ([TT02](https://pat.apps.tt02.altinn.no/pat/varemerke/swagger/index.html) / [Prod](https://pat.apps.altinn.no/pat/varemerke/swagger/index.html)) describes the whole request: the multipart parts, the attachment types with MIME types and limits, the responses and what to do after the application is created. This page covers only what is not there.

## Prefill Schema

Send the application data as the `varemerkeData-prefill` part with `Content-Type: application/json`. XML is not accepted, so there is no XSD.

Download the JSON Schema from the form, so you get the deployed version (no token needed):

- TT02: [api/jsonschema/varemerkeData-prefill](https://pat.apps.tt02.altinn.no/pat/varemerke/api/jsonschema/varemerkeData-prefill)
- Production: [api/jsonschema/varemerkeData-prefill](https://pat.apps.altinn.no/pat/varemerke/api/jsonschema/varemerkeData-prefill)

## Country Codes

Look up valid country codes with the options endpoint, and use the returned `value` (not the `label`) in the prefill:

`GET {{basePath}}/pat/varemerke/api/options/{optionsId}?language=nb`

- `countries` for addresses, such as `applicants[].country`
- `priorityCountries` for `priorities[].countryCode` and the exhibition `countryCode`

## Self-Identified (Email) Users

See [Self-Identified (Email) Users](../../README.md#self-identified-email-users) in the main README. This form uses the `submitter` object.

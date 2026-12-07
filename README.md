# Altinn Integration Docs

How to create a prefilled application in one of the Norwegian Industrial Property Office's (Patentstyret) Altinn 3 forms from your own system. The applicant then opens it in Altinn to check and submit it.

Each form's Swagger page lists its data types, attachment types, MIME types and limits. This page covers what is the same for all forms, and each form's page under [docs/](docs) covers what is specific to that form.

## Table of Contents

- [Authentication](#authentication)
- [Available Forms](#available-forms)
- [Environments](#environments)
  - [Testing in TT02](#testing-in-tt02)
- [Creating Instances with Prefill Data](#creating-instances-with-prefill-data)
  - [Attachments](#attachments)
  - [Self-Identified (Email) Users](#self-identified-email-users)
  - [Responses and Errors](#responses-and-errors)
- [After Instance Creation](#after-instance-creation)
- [Postman Collection](#postman-collection)

## Authentication

Log the applicant in with [ID-porten](https://docs.altinn.studio/en/authorization/getting-started/authentication/id-porten/) and request the scopes `altinn:instances.read` and `altinn:instances.write`. Exchange the ID-porten access token for an Altinn token with the [token exchange endpoint](https://docs.altinn.studio/en/api/authentication/spec/) (token provider `id-porten`), and send the Altinn token as `Authorization: Bearer` on every call.

The person can create an application for themselves, or for an organisation they represent: set `instanceOwner` to the organisation (see [Creating Instances](#creating-instances-with-prefill-data)). They need a role or access package for the organisation in Altinn; a general manager (daglig leder) normally has it.

> **Only a logged-in person can create applications.** Your organisation's own Maskinporten token and system users aren't supported, because the forms need a person who checks and submits, and signs and pays where the form requires it. The trademark form (`varemerke`) rejects them with an error.

The forms are standard Altinn 3 apps. Altinn's own documentation: [End User Systems Guide](https://docs.altinn.studio/en/api/guides/endusersystems/submitdata/), [Instances API](https://docs.altinn.studio/en/api/apps/instances/), [Data Elements API](https://docs.altinn.studio/en/api/apps/data-elements/), [Validation API](https://docs.altinn.studio/en/api/apps/validation/) and the [App API OpenAPI spec](https://docs.altinn.studio/en/api/apps/spec/).

## Available Forms

Swagger is at `{{basePath}}/pat/{{app}}/swagger`, and a form on Altinn v9 serves its prefill schema at `{{basePath}}/pat/{{app}}/api/jsonschema/{prefill part}` (no token needed). The form name links to the form's own page.

| Form | `{{app}}` | Prefill part | Swagger | Prefill schema |
|------|-----------|--------------|---------|----------------|
| [Correspondence](docs/correspondence/README.md) | `correspondence` | `correspondenceData-prefill` | [TT02](https://pat.apps.tt02.altinn.no/pat/correspondence/swagger) · [Prod](https://pat.apps.altinn.no/pat/correspondence/swagger) | [JSON](docs/correspondence/CorrespondenceDataPrefill.schema.json) |
| [Patent](docs/patent/README.md) | `patent` | `patentData-prefill` | [TT02](https://pat.apps.tt02.altinn.no/pat/patent/swagger) · [Prod](https://pat.apps.altinn.no/pat/patent/swagger) | [JSON](docs/patent/PatentDataPrefill.schema.json) |
| [Design](docs/design/README.md) | `design` | `designData-prefill` | [TT02](https://pat.apps.tt02.altinn.no/pat/design/swagger) · [Prod](https://pat.apps.altinn.no/pat/design/swagger) | [JSON](docs/design/DesignDataPrefill.schema.json) |
| [Trademark](docs/varemerke/README.md) | `varemerke` | `varemerkeData-prefill` | [TT02](https://pat.apps.tt02.altinn.no/pat/varemerke/swagger) · [Prod](https://pat.apps.altinn.no/pat/varemerke/swagger) | [TT02](https://pat.apps.tt02.altinn.no/pat/varemerke/api/jsonschema/varemerkeData-prefill) · [Prod](https://pat.apps.altinn.no/pat/varemerke/api/jsonschema/varemerkeData-prefill) |
| [Ansvarsmerke](docs/ansvarsmerke/README.md) | `ansvarsmerke` | `ansvarsmerkeData-prefill` | [TT02](https://pat.apps.tt02.altinn.no/pat/ansvarsmerke/swagger) · [Prod](https://pat.apps.altinn.no/pat/ansvarsmerke/swagger) | [JSON](docs/ansvarsmerke/AnsvarsmerkeDataPrefill.schema.json) |
| [Endringsskjema](docs/endringsskjema/README.md) | `endringsskjema` | `endringsskjemaData-prefill` | [TT02](https://pat.apps.tt02.altinn.no/pat/endringsskjema/swagger) · [Prod](https://pat.apps.altinn.no/pat/endringsskjema/swagger) | [JSON](docs/endringsskjema/EndringsskjemaDataPrefill.schema.json) |
| [EP-Validering](docs/ep-validation/README.md) | `ep-validering` | `epValideringData-prefill` | [TT02](https://pat.apps.tt02.altinn.no/pat/ep-validering/swagger) · [Prod](https://pat.apps.altinn.no/pat/ep-validering/swagger) | [JSON](docs/ep-validation/EpValideringDataPrefill.schema.json) |
| [Klagesaker](docs/klagesaker-op/README.md) | `klagesaker-op` | `klagesaker-opData-prefill` | [TT02](https://pat.apps.tt02.altinn.no/pat/klagesaker-op/swagger) · [Prod](https://pat.apps.altinn.no/pat/klagesaker-op/swagger) | [JSON](docs/klagesaker-op/OPDataPrefill.schema.json) |

Validate against the JSON Schema. Most forms also have an XSD in their folder, for XML tooling, but it does not express all rules (for example role-dependent required fields). A schema served by the form is always the deployed version; the others are copies in this repository.

## Environments

| Environment | `{{basePath}}` |
|-------------|----------------|
| Test (TT02) | `https://pat.apps.tt02.altinn.no` |
| Production | `https://pat.apps.altinn.no` |

### Testing in TT02

Don't use real national identity numbers or organisation numbers in TT02. TT02 uses the synthetic [Tenor test population](https://www.skatteetaten.no/skjema/testdata/). To get a test user:

1. Open a form's login page in TT02 and choose **TestID**.
2. Click **Find random user** (a person) or **Find random CEO** (an organisation).
3. Copy the national identity number, then click **Authenticate**.

Example: TestID `04857194662`, `partyId` `51841311`.

Use the test party's `partyId` when you create instances on its behalf. You can see it in the browser URL of an instance, just before the instance GUID (`.../instance/{partyId}/{instanceGuid}/...`). In production, use the `partyId` from your Altinn token.

## Creating Instances with Prefill Data

Send one `multipart/form-data` request to `POST {{basePath}}/pat/{{app}}/instances` ([standard Altinn instantiation](https://docs.altinn.studio/en/api/apps/instances/#create-instance)) with these parts:

| Part name | Content-Type | Content |
|-----------|--------------|---------|
| `instance` | `application/json` | The instance owner: `{"instanceOwner":{"partyId":"..."}}`. You can also use `personNumber` or `organisationNumber`, or `username` for [self-identified users](#self-identified-email-users). |
| `{{app}}Data-prefill` | `application/json` | The application data, following the form's [prefill schema](#available-forms). |
| `fileAttachment-*` | The file's MIME type | Optional [attachments](#attachments), one part per file. |

Example for the Correspondence form:

```http
POST {{basePath}}/pat/correspondence/instances
Authorization: Bearer {{altinnToken}}
Content-Type: multipart/form-data; boundary=boundary

--boundary
Content-Disposition: form-data; name="instance"
Content-Type: application/json

{"instanceOwner":{"partyId":"51109100"}}

--boundary
Content-Disposition: form-data; name="correspondenceData-prefill"
Content-Type: application/json

{
    "domain": "trademark",
    "inquiryMessage": "Status on my application",
    "contactEmail": "test@example.com",
    "ipCases": ["202200912"]
}

--boundary
Content-Disposition: form-data; name="fileAttachment-MainLetter"; filename="document.pdf"
Content-Type: application/pdf

<binary-file-content>
--boundary--
```

### Attachments

Each form's Swagger page lists its data types with the allowed number of files and MIME types. You can upload to the ones that start with `fileAttachment-`.

- Use the data type as the part name, e.g. `fileAttachment-MainLetter`.
- Set `Content-Type` to one of the allowed MIME types, and give a `filename` with a matching extension. Filenames must be unique within the instance.
- Repeat the part to upload several files to the same data type, up to the allowed number.

You can also upload attachments after the instance is created, with the [Data Elements API](https://docs.altinn.studio/en/api/apps/data-elements/).

### Self-Identified (Email) Users

For users without a Norwegian national identity number or organisation number, set `username` instead of `partyId`:

```json
{"instanceOwner":{"username":"test@example.no"}}
```

There is no register data for these users, so the Requestor fields stay blank unless the prefill contains a submitter object:

| Form | Prefill object |
|------|----------------|
| Patent, Correspondence, Trademark, Design, EP-Validering | `submitter` |
| Ansvarsmerke | `selfIdentifiedSubmitter` |

- Give either a person name (`firstName` + `lastName`) or a `companyName`, plus the address (`streetAddress`, `postalCode`, `city`, `country`). See the form's JSON Schema for the exact structure.
- `customerNumber` (where supported) is optional. If you already have a Patentstyret customer number, it links the application to your customer record.
- For users identified by national identity number or organisation number, register data takes precedence over the submitter object.
- Correspondence: self-identified users can't search for their own cases, but you can prefill cases with `ipCases`. If `contactName` is omitted, it is set from the submitter's name.

### Responses and Errors

| Status | Meaning | What to do |
|--------|---------|------------|
| `201 Created` | The instance was created. The body is the instance. | Save `id` (`{{instanceOwnerPartyId}}/{{instanceGuid}}`). |
| `400 Bad Request` | The prefill or an attachment is invalid: it does not match the schema, required fields are missing, or an attachment has the wrong data type, MIME type or count. | Fix the request and send it again. |
| `401` / `403` | The token is missing or invalid, or the party has no access to the form. | Check the token and `instanceOwner`. |
| `500 Internal Server Error` | The instance could not be created or set up. | On Altinn v9, read `recommendedAction` (below). Otherwise, try again later or contact Patentstyret. |

#### Instance creation on Altinn v9

Patentstyret's forms are moving to [Altinn v9](https://docs.altinn.studio/nb/altinn-studio/v9/new-in-v9/) (in Norwegian). The request and the prefill schemas stay the same, but a v9 form stores the instance first and then sets it up in a workflow engine. If the setup fails, the `500` response is [Problem Details](https://www.rfc-editor.org/rfc/rfc9457) that tell you whether you can send the request again:

```json
{
  "title": "Instance initialization failed.",
  "status": 500,
  "initializationState": "workflowNotAccepted",
  "recommendedAction": "retryInstanceCreation",
  "instanceDeleted": true,
  "instanceId": "51109100/2320f06c-47a1-4b52-83b4-5c4dc13c65b7"
}
```

| `recommendedAction` | What to do |
|---------------------|------------|
| `retryInstanceCreation` | The instance was deleted. Send the request again. |
| `inspectInstance` | An instance may exist. Look it up with `GET {{basePath}}/pat/{{app}}/instances/{instanceId}` before you send the request again, so you don't create a duplicate. Delete it if you don't want to use it. |
| `resumeCurrentTask` | The instance exists. Don't create a new one. Call `resumeEndpoint` (`POST .../process/resume`) later, and contact Patentstyret with the `instanceId` if it keeps failing. |

Instance creation can also take longer on v9. If your HTTP client times out, the instance may still have been created: list the party's active instances with `GET {{basePath}}/pat/{{app}}/instances/{{instanceOwnerPartyId}}/active` before you try again.

## After Instance Creation

- **Open the form in a browser** at `{{basePath}}/pat/{{app}}/#/instance/{{instanceOwnerPartyId}}/{{instanceGuid}}`. The applicant checks and submits the application there, and signs and pays where the form requires it. Forms on Altinn v9 use the same path without `#/` and redirect the old link.
- **Check what is missing** with `GET {{basePath}}/pat/{{app}}/instances/{{instanceOwnerPartyId}}/{{instanceGuid}}/validate` ([Validation API](https://docs.altinn.studio/en/api/apps/validation/)). An empty list means the application is complete. Don't use `.../data/{dataGuid}/validate`, which Altinn v9 removes.

## Postman Collection

The [postman/](postman) directory has a sample collection for the Correspondence form: authentication (a local test token, and a token exchange example), creating an instance with prefill, uploading attachments and validating. Import it, and set `basePath` (e.g. `https://pat.apps.tt02.altinn.no`), `altinnToken` and `instanceOwnerPartyId`.

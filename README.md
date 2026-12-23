# HubSpot SDK for Blood

A HubSpot CRM client for [Blood](https://blood-lang.org/). You can use it in two ways:

- **Untyped:** name objects and properties with text. You need only the `hubspot` package.
- **Typed:** pull the definition of your portal, and generate a Blood type for each object. The
  compiler then checks your property names, value types, choices, pipeline stages and association
  labels.

The SDK uses version `2026-09` of the HubSpot API.

## Status

The automated tests use a simulated HubSpot. `pull`, `generate`, `check`, reads, searches, writes, links
and batches also ran against one real portal, through a local relay. A separate workflow connects to
HubSpot directly with Blood's own TLS, but only as far as HubSpot's answer to a token that is not valid.

Blood is early pre-alpha, and its authors say not to use its TLS in production. Use a test portal, not
production data.

## Packages

| Folder | What it is |
| --- | --- |
| `hubspot` | The client. |
| `cli` | The `hubspot` command: `pull`, `generate` and `check`. |
| `gen` | The generator. It does no input or output. |
| `example` | A made-up portal, the types generated from it, and code that uses them. |

## Add the client

Add this to your `package.blood`:

```
Dep {
    name: "hubspot"
    source: .Git { url: "https://github.com/kcc989/blood-spot", branch: "main", path: "hubspot" }
    caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
}
```

Your workspace must also give the `http` package its capabilities. Copy the `grants` list from
[`workspace.blood`](workspace.blood).

## Untyped use

```
pub fn main() {
    provide { http.Client.Host } {
        let token = std.sys.Env.var("HUBSPOT_ACCESS_TOKEN") ?? ""
        provide { hubspot.Api.Live(hubspot.Config { token }) } {
            try {
                let contact = hubspot.raw.get("contacts", "123", ["email", "firstname"])?
                std.sys.Stdio.eprintln(contact.id)
            } catch { e => std.sys.Stdio.eprintln(e.describe()) }
        }
    }
}
```

### Get a token

Use a HubSpot [service key](https://developers.hubspot.com/docs/apps/developer-platform/build-apps/authentication/account-service-keys).
It belongs to the HubSpot account, not to a person. A private app token or an OAuth access token also
works, but this package does not get or refresh OAuth tokens.

Give the key the `crm.objects.<object>.read` scope for each object that you want to pull, such as
`crm.objects.contacts.read`, and `crm.objects.custom.read` for custom objects. The
`crm.schemas.<object>.read` scopes are not enough, because HubSpot does not accept them for
association labels. Add the write scopes only for a program that changes records.

## Typed use

1. Build the command, in a clone of this repository:

   ```
   blood pkg fetch
   blood build cli -o bin/hubspot
   ```

2. Pull the portal. This reads every object that the token can read, with all properties, choices,
   pipelines and association labels, and writes `portal.json`:

   ```
   export HUBSPOT_ACCESS_TOKEN=...
   bin/hubspot pull
   ```

   To read only some objects, add `--objects contacts,deals`.

3. Generate the types. This writes the package `portal` and does not use the network:

   ```
   bin/hubspot generate
   ```

4. Commit `portal.json` and the `portal` folder. Your builds then do not need HubSpot.

Now use the types:

```
let page = hubspot.Query.new(portal.Deal.select().with(portal.Deal.dealname()))
    .filter(portal.Deal.dealstage().eq(.SalesClosedWon))
    .filter(portal.Deal.amount().gt(10_000.0))
    .run()?
for deal in page.records {
    let name: Option<str> = deal.get(portal.Deal.dealname())?
}
```

[`example/app/main.blood`](example/app/main.blood) has more.

Blood can't always infer the object for a list that you write in the call. Name it then:
`hubspot.archive_many<portal.Contact>([id])`.

### What the compiler finds

- a property that does not exist, or that belongs to another object
- a value of the wrong type
- a write to a read-only property
- a choice or a pipeline stage that does not exist
- a link between the wrong objects

### What it finds only when the code runs

- **A property that you did not request.** `get` fails with `NotRequested`. `.None` always means
  that the property is empty in HubSpot.
- **A choice that is newer than `portal.json`.** It becomes `.Unlisted("...")`, so old code
  continues to work.

### Find changes in the portal

```
bin/hubspot check
```

This pulls the portal again and lists what changed. It exits with `1` if `portal.json` or the
generated types are out of date, and with `2` if it can't tell. `check --offline` compares only the
files, so CI can use it without a token.

## What the client does for you

- **Rate limits:** it sends at most 100 requests in 10 seconds. Change `max_requests` in `Config`
  if your plan allows more. The limit is for one process. HubSpot counts all processes together.
- **Retries:** it waits and tries again after a rate limit. It sends a request again after a server
  error or a lost connection only if that can't create something twice. It does not try again after
  the daily limit.
- **Batches:** reads of more than 100 records become more than one request. Writes of more than 100
  are refused, so that you decide what to do if one batch fails.

## Limits

- Only the CRM: objects, properties, associations and search. There is no support for marketing,
  CMS, files, webhooks or OAuth.
- Numbers are `f64`. For a number with many digits, use `get_text`.
- HubSpot does not list its standard object types, so `cli/pull.blood` has the list.
- HubSpot leaves sensitive properties out of the definition.
- Custom objects have the ID from the portal that you pulled. Another portal, such as a sandbox, has
  other IDs, so pull and generate for each one.

## Development

```
blood pkg fetch
blood check
blood test
blood build cli -o bin/hubspot
bin/hubspot check --offline --definition example/portal.json --out example/portal
```

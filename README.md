# Trial participant check (ID reader .NET, C#)

Confirms a clinical-trial participant at each visit. This repo is the ID reader .NET version (C#).

A selfie at check-in is matched to the enrolment photo so visits stay tied to one person.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Running it

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## Related

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Only tested on the hardware I had around, so your mileage may vary.

# Windows .NET: Registration liveness

Checks that someone registering online is physically in front of the camera. This is the Windows .NET version, written in C#.

A short live capture, then a liveness verdict. Printed photos and screen replays should fail.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

Keep the engine files next to the built executable, or the service can't find them.

Fixes and questions are welcome. Open an issue if something breaks.

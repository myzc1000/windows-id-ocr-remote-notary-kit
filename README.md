# Remote Notary Identity Verification on Windows .NET ID OCR

> Verify signers before a remote notarization session.

**Engine:** Document service, port 8082  
**Deployment:** On-premise Windows  
**Language:** C#  
**SDK repo:** [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows)

## Run it

1. Start the document service on port 8082 and activate it.
2. Run `dotnet run`.
3. Open the frontend page on the port shown in the console.

## Troubleshooting

- **`errorCode` not 0.** Check the status codes. `LICENSE_*` codes mean re-activate with a valid key.
- **Poor reads.** Use flat, evenly lit documents and test only with samples you have permission to use.

## How it works

```
Browser  ->  Backend (C#, :8000)  ->  FaceOnLive service (:8082)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `Program.cs`
- `DocumentClient.cs`
- `RemoteNotary.csproj`

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8082` | Address of the on-premise service |
| `SdkService:BaseUrl` | `http://127.0.0.1:8082` | Service address in `appsettings.json` |

## About the use case

Notaries must confirm identity and presence. Keep the session recording and the verification result together.

## Questions

Open a discussion for questions about this sample. Engine behaviour is covered in the [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows docs.

## API Layer

Each file in `lib/api/` maps to one backend resource. All files use `ApiClient` as the base HTTP client.

### ApiClient (`api_client.dart`)
- Reads JWT from `flutter_secure_storage` and injects it into every request header
- All requests have a 10-second timeout — returns a 408 response on timeout
- Methods: `get`, `post`, `patch`, `delete`

### Adding a new API call
1. Identify which resource it belongs to (e.g. blocks, logs)
2. Open the corresponding file in `lib/api/`
3. Add a new `static Future` method calling `ApiClient.get/post/patch/delete`
4. Decode the response with `jsonDecode(res.body)`

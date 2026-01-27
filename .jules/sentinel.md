## 2025-10-26 - [Manual JSON Construction Risk]
**Vulnerability:** The application constructs complex JSON payloads for the device by manually concatenating strings read from user-provided zip files (`combinedJsonBuilder`).
**Learning:** This pattern bypasses the safety guarantees of a JSON serializer. If the input strings (e.g., `general.json` inside the zip) are malformed or maliciously crafted, the resulting "combined" JSON will be invalid or dangerous when sent to the device.
**Prevention:** Always validate JSON fragments using `JsonDocument.Parse` or `JsonSerializer` before using them in manual string concatenation, or preferably, deserialize them into objects and re-serialize the full structure to ensure validity.

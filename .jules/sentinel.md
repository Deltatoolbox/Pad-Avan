## 2025-02-18 - Sensitive Data Exposure in Logs
**Vulnerability:** The application was logging the full configuration JSON, including all button macros and keys, to standard output (`Console.WriteLine`) during the "Send to Device" operation.
**Learning:** Developers often use `Console.WriteLine` for debugging in desktop apps, forgetting that this output is visible and persistable. `System.Diagnostics.Debug.WriteLine` is safer as it's stripped in Release builds.
**Prevention:** Use conditional logging (e.g., `#if DEBUG`) or proper logging frameworks with sensitivity levels. Avoid logging entire configuration objects.

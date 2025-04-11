This feature allows users to upload and send images along with their messages in both direct and group chats. The implementation uses Firebase Storage for file uploads and Firestore to store message metadata including the image URL.

---

## Issues, Risks & Priorities

| Issue                                                                 | Risk Level | Priority | Notes / Suggested Fix                                                                 |
|-----------------------------------------------------------------------|------------|----------|----------------------------------------------------------------------------------------|
| File validation missing (type, size)                                  | Medium     | Medium   | Add client-side checks to restrict file size and validate MIME type                   |
| No upload progress or failure feedback                                | Medium     | Medium   | Introduce a loading spinner or toast notification for better UX                       |
| No image preview before sending                                       | Low        | Low      | Consider adding a small preview thumbnail after file selection                        |
| Firebase Storage path may overwrite existing files (same file names) | High       | High     | Append unique identifier (e.g., timestamp or UUID) to file name before upload         |
| No retry mechanism on upload failure                                  | Medium     | Medium   | To add

**Overall Risk**: Low to medium  
The feature builds on stable Firebase services and the code is simple, but edge cases like file overwrites and missing feedback can affect reliability and user experience.

**Overall Priority**: High  
This is a core feature, expected in modern messaging apps. Addressing the identified issues will ensure robustness and usability.


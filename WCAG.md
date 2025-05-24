# ♿ WCAG Accessibility Compliance

Overview of accessibility features and audit results.

Includes:
- Keyboard nav
- Contrast ratios
- ARIA support

# ✅ WCAG 2.1 Level A and AA Compliance
This document summarizes the accessibility status of our anonymous mushroom identification platform with reference to the [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/). The table below indicates which criteria are fully met, partially met, not implemented, or not applicable.

---

## ✅ Legend

| Emoji | Meaning              |
|-------|----------------------|
| ✅    | Fully compliant      |
| 🟡    | Partially compliant  |
| ❌    | Not implemented      |
| ⛔    | Not applicable       |

---

## Accessibility Compliance Table

| WCAG Criterion | Description                                           | Status        |
|----------------|-------------------------------------------------------|----------------|
| 1.1.1          | Non-text Content                                      | ✅ Fully compliant |
| 1.2.1          | Audio-only and Video-only (Prerecorded)              | ⛔ Not applicable |
| 1.2.2          | Captions (Prerecorded)                                | ⛔ Not applicable |
| 1.2.3          | Audio Description or Media Alternative (Prerecorded)  | ⛔ Not applicable |
| 1.2.4          | Captions (Live)                                       | ⛔ Not applicable |
| 1.2.5          | Audio Description (Prerecorded)                       | ⛔ Not applicable |
| 1.3.1          | Info and Relationships                                | ✅ Fully compliant |
| 1.3.2          | Meaningful Sequence                                   | ✅ Fully compliant |
| 1.3.3          | Sensory Characteristics                               | ❌ Not implemented |
| 1.4.1          | Use of Color                                          | ❌ Not implemented |
| 1.4.2          | Audio Control                                         | ⛔ Not applicable |
| 1.4.3          | Contrast (Minimum)                                    | ✅ Fully compliant |
| 1.4.4          | Resize Text                                           | ✅ Fully compliant |
| 1.4.5          | Images of Text                                        | ✅ Compliant, except logo |
| 1.4.10         | Reflow                                                | ✅ Fully compliant |
| 1.4.11         | Non-text Contrast                                     | ✅ Fully compliant |
| 1.4.12         | Text Spacing                                          | ✅ Fully compliant |
| 1.4.13         | Content on Hover or Focus                             | ❌ Not implemented |
| 2.1.1          | Keyboard                                              | ✅ Fully compliant |
| 2.1.2          | No Keyboard Trap                                      | ❌ Not implemented |
| 2.1.4          | Character Key Shortcuts                               | ❌ Not implemented |
| 2.2.1          | Timing Adjustable                                     | ❌ Not implemented |
| 2.2.2          | Pause, Stop, Hide                                     | ❌ Not implemented |
| 2.3.1          | Three Flashes or Below Threshold                      | ✅ Fully compliant |
| 2.4.1          | Bypass Blocks                                         | ✅ Fully compliant |
| 2.4.2          | Page Titled                                           | ✅ Fully compliant |
| 2.4.3          | Focus Order                                           | ✅ Fully compliant |
| 2.4.4          | Link Purpose (In Context)                             | ✅ Fully compliant |
| 2.4.5          | Multiple Ways                                         | ✅ Fully compliant |
| 2.4.6          | Headings and Labels                                   | ✅ Fully compliant |
| 2.4.7          | Focus Visible                                         | 🟡 Partially compliant |
| 3.1.1          | Language of Page                                      | 🟡 Partially compliant |
| 3.1.2          | Language of Parts                                     | 🟡 Partially compliant |
| 3.2.1          | On Focus                                              | ✅ Fully compliant |
| 3.2.2          | On Input                                              | ✅ Fully compliant |
| 3.3.1          | Error Identification                                  | ✅ Fully compliant |
| 3.3.2          | Labels or Instructions                                | ✅ Fully compliant |
| 3.3.3          | Error Suggestion                                      | ✅ Fully compliant |
| 3.3.4          | Error Prevention (Legal, Financial, Data)             | ✅ Fully compliant |
| 4.1.1          | Parsing                                               | ✅ Fully compliant |
| 4.1.2          | Name, Role, Value                                     | 🟡 Partially compliant |

---

## Notes

- Criteria marked “not applicable” are excluded due to lack of audio/video content.
- Partial compliance is often due to missing HTML attributes (e.g., `lang`) or incomplete hover/focus handling.
- Further improvements are planned for keyboard accessibility and content presentation on hover.

📄 For implementation notes and audit results, see [wcag.tex](../results/wcag.tex)

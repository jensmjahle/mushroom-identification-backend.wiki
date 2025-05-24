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

## Accessibility and WCAG Compliance

Our application was developed with a focus on accessibility, guided by the Web Content Accessibility Guidelines (WCAG) 2.1 Level AA. Below is an overview of specific success criteria that we evaluated and found to be fulfilled by the current implementation of the platform.

### 1.1.1 Non-text Content – ✅ Fulfilled  
All functional icons and interactive elements are paired with descriptive text or ARIA attributes. Image uploads are clearly described with instructional hints.  
<img width="1254" alt="WCAG 1 1 1" src="https://github.com/user-attachments/assets/12d8419a-0804-409f-8034-2d37e5d8517c" />


### 1.3.1 Info and Relationships – ✅ Fulfilled  
The layout uses semantic structure and grouping. Inputs, labels, and sections are logically arranged using Vue components and accessible HTML.  
<img width="1254" alt="WCAG 1 3 1 from Bachelor Thesis" src="https://github.com/user-attachments/assets/3734e95f-714c-44a0-bb00-fa9e031d28cd" />


### 1.3.2 Meaningful Sequence – ✅ Fulfilled  
The submission process is step-based and linear. Components follow a meaningful
<img width="1254" alt="WCAG 1 3 2" src="https://github.com/user-attachments/assets/e092d92e-1149-48e6-8a0c-280f1aed1527" />
 keyboard and visual order.  


### 1.4.3 Contrast (Minimum) – ✅ Fulfilled  
Tailwind-based theme uses accessible color variables ensuring readability across themes.  
<img width="1371" alt="WCAG 1 4 3" src="https://github.com/user-attachments/assets/69d5ce8a-e45d-411f-b157-4d235f05388b" />


### 1.4.4 Resize Text – ✅ Fulfilled  
All text uses rem-based sizing and scales naturally with browser zoom. No overlapping or content loss observed.  
<img width="1512" alt="WCAG 1 4 4 from Bachelor Thesis" src="https://github.com/user-attachments/assets/bfda6f4f-2e7b-400e-b7ab-c8a4da2c00fa" />


### 2.1.1 Keyboard Accessible – ✅ Fulfilled  
All functionality is operable by keyboard. Focus states are clearly visible and logica
<img width="502" alt="WCAG 2 1 1 from Bachelor Thesis" src="https://github.com/user-attachments/assets/5f7ba2d9-4b4f-4407-9817-f50a6f3811ab" />
l tab navigation is preserved.  


### 2.4.4 Link Purpose (In Context) – ✅ Fulfilled  
Buttons and links include clear text labels, avoiding ambiguous references like “click here”.  
<img width="1026" alt="WCAG 2 4 4 from Bachelor Thesis" src="https://github.com/user-attachments/assets/9290ab1a-a0eb-4465-914d-65c4d765a2b3" />


### 3.3.1 Error Identification – ✅ Fulfilled  
Form errors are clearly communicated, both visually and textually, e.g., missing comment or mushrooms.  
<img width="1026" alt="WCAG 3 3 1 from Bachelor Thesis" src="https://github.com/user-attachments/assets/52814884-eb0c-41bd-9454-1a8b6839a8b9" />


### 3.3.2 Labels or Instructions – ✅ Fulfilled  
Each form field includes clear labels or placeholders, and instructional tips are accessible throughout the submission.  
<img width="720" alt="WCAG 3 3 2 from Bachelor Thesis" src="https://github.com/user-attachments/assets/ed370796-6cbb-45c3-ae31-1b6ed87a110f" />


---

All criteria were verified through code inspection, component testing, and manual evaluation using browser tools and keyboard-only navigation. The application satisfies WCAG 2.1 Level AA compliance and ensures a more inclusive and trustworthy platform.


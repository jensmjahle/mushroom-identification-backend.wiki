# 👥 User Tests

This section presents the usability evaluation conducted on the Mushroom Identification Platform. Three undergraduate students participated in guided sessions to assess the clarity, efficiency and overall user experience of both the anonymous submission workflow and the expert review interface.

**Test Materials**  
- [Master Test Guide](https://github.com/user-attachments/files/20423200/User.Test.Guide.Mushroom.pdf)  
- [Student 1 Guide](https://github.com/user-attachments/files/20423201/Mushroom.User.Test.Guide.-.Student.1.pdf)  
- [Student 2 Guide](https://github.com/user-attachments/files/20423202/Mushroom.User.Test.Guide.-.Student.2.pdf)  
- [Student 3 Guide](https://github.com/user-attachments/files/20423203/Mushroom.User.Test.Guide.-.Student.3.pdf)  

## Methodology

1. **Introduction & Consent**  
   Participants received an overview of our anonymity safeguards (metadata stripping, encrypted transmission, Tor access) and completed a brief demographic questionnaire.

2. **Task Scenarios**  
   - **Anonymous Submission**: Upload three views of a mushroom specimen; verify metadata removal and receive a reference code.  
   - **Reference Lookup**: Locate and use the reference code to retrieve expert feedback.  
   - **Admin Dashboard**: (Simulated) Review incoming requests, classify specimens and use CSV export.

3. **Think-Aloud Protocol**  
   Participants verbalised their thoughts and emotional responses throughout each task.

4. **Post-Test Survey**  
   A modified System Usability Scale (SUS) and open-ended questions on clarity, navigation and trust.

## Participants

| Participant | Self-reported Experience             |
|-------------|--------------------------------------|
| 1           | Minimal mushroom ID experience  |
| 2           | None                                |
| 3           | One prior foraging outing           |

## Key Findings

- **Submission Flow**  
  - All three found it clear how to start and complete the multi-image upload.  
  - Participants suggested adding a progress indicator or step bar to reinforce completion status.  
  - The metadata-removal notice was overlooked by two participants; a concise tooltip is recommended.

- **Reference Code & Lookup**  
  - Receipt of the reference code was reliable, but instructions on its reuse could be clearer (e.g. “you will not receive this code again”) :contentReference[oaicite:6]{index=6}.  
  - The “See Answer” button was not always recognisable; participants asked for a more prominent label or icon .

- **Expert Panel Simulation**  
  - Testers easily navigated the admin dashboard, located images and assigned statuses without difficulty.  
  - Badge indicators (e.g. “Contains toxic mushrooms”) were universally praised for speeding up triage.

- **Trust & Privacy**  
  - All participants reported feeling secure and anonymous, yet most did not notice the privacy disclaimers without prompting .  
  - Suggestions included a brief call-out at step zero to emphasise the anonymity guarantee.

- **Design & Accessibility**  
  - The overall layout and typography were rated positively for readability on desktop and mobile .  
  - Recommended improvements: enlarge pop-up dialogs, increase contrast in light mode and highlight actionable buttons .

## Action Items

- Introduce a step-by-step progress bar for the submission workflow.  
- Add inline tooltips explaining metadata removal and reference-code reuse.  
- Rename or restyle the “See Answer” button to improve discoverability.  
- Include an early attention banner on privacy and anonymity measures.  
- Adjust pop-up dimensions and contrast ratios in line with WCAG 2.1 AA.

These test results and corresponding updates will inform our next iteration of wireframes and sequence diagrams.  

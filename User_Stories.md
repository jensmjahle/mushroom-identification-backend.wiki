## 🧑‍💻 User Stories

### User Stories

- **As a User**, I want to be able to upload a picture of a mushroom  
  **So that** I can have it identified by an expert.

- **As a Mushroom Expert**, I want to be able to view user requests and provide feedback  
  **So that** users can receive accurate information.

- **As an Administrator**, I want to be able to moderate content and manage users  
  **So that** I can ensure the service remains safe, relevant, and user-friendly. :contentReference[oaicite:0]{index=0}

### Scenarios

#### Curious User Learning About Psychoactive Mushrooms  
**Scenario: Accessing Educational Resources**  
- **Given** that I am visiting the platform for the first time,  
- **When** I navigate to the “Information” section,  
- **Then** I should see general educational content about psychoactive mushrooms, including identification guidelines and risks.

#### Anxious User Concerned About Security and Anonymity  
**Scenario: Reviewing Security Information**  
- **Given** that I am a new user,  
- **When** I visit the FAQ or Security section,  
- **Then** I should find clear explanations about anonymity, data handling, and security measures.

#### Mushroom Expert Handling a User Request  
**Scenario: Processing a User Request**  
- **Given** that I am an expert with login access,  
- **When** I log into the platform,  
- **Then** I should see a list of pending user requests with images and descriptions,  
  And I should be able to mark a request as “In Progress” or “Completed.”

#### Administrator Viewing the Request Queue  
**Scenario: Viewing the Request Queue**  
- **Given** that I am logged in as an administrator,  
- **When** I open the admin panel,  
- **Then** I should see a dashboard listing all requests with their statuses (e.g., “Pending,” “In Progress,” “Completed”).

#### Administrator Exporting a List of Completed Requests  
**Scenario: Exporting Request Data**  
- **Given** that I am in the admin panel,  
- **When** I click the “Export Completed Requests” button,  
- **Then** I should be able to download a CSV/Excel file containing details of completed requests.

#### Mushroom Expert Requesting Additional Images  
**Scenario: Requesting Additional Images**  
- **Given** that I am reviewing a user request,  
- **When** I determine that the provided images are unclear,  
- **Then** I should be able to send a message to the user asking for more images or details,  
  And the user should be notified of the request in their chat space. :contentReference[oaicite:1]{index=1}

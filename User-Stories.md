 User Stories - EcoAventura

This section contains the User Stories (US) for the **EcoAventura** project, structured according to the INVEST standard and adapted to the system’s actual functionality.

---

## User Story Index

| ID | Story | Summary | Category |
| :--- | :--- | :--- | :--- |
| [**HU001**](#hu001---registration-and-login) | Registration and Login | Access to the system and user profile. | Authentication |
| [**HU002**](#hu002---password-recovery) | Password Recovery | Secure password reset via email. | Authentication |
| [**HU003**](#hu003---exploration-of-ecotourism-destinations) | Destination Exploration | List of sites with photos and descriptions. | Navigation |
| [**HU004**](#hu004---category-filters) | Category Filters | Efficient search by dynamic categories. | Navigation |
| [**HU005**](#hu005---interactive-map-and-geolocation) | Interactive Map | Geographic display of destinations. | Navigation |
| [**HU006**](#hu006---save-favorite-places) | Save Favorite Places | Personalized list of points of interest. | Interaction |
| [**HU007**](#hu007---ratings-and-reviews) | Ratings and Reviews | Community rating and review system. | Interaction |
| [**HU008**](#hu008---virtual-assistant-chatbot-ai) | Virtual Assistant (AI) | Chatbot to answer questions in real time. | Interaction |
| [**HU009**](#hu009---review-moderation) | Review Moderation | Comment management by administrators. | Administration |
| [**HU010**](#hu010---management-panel) | Moderation Panel | Tools for managing users and partners. | Administration |
| [**HU011**](#hu011---location-management-and-image-optimization) | Location Management | Creation of destinations with photo optimization. | Administration |
| [**HU012**](#hu012---visit-statistics) | Visit Statistics | Popularity metrics and trends. | Administration |
| [**HU013**](#hu013---notifications) | Notifications | Custom alerts regarding statuses and requests. | System |
| [**HU014**](#hu014---multi-platform-web-and-mobile) | Multi-platform | Synchronized access and responsive design. | System |
| [**HU015**](#hu015---accessibility-and-inclusion) | Accessibility and Inclusion | WCAG standards for users with disabilities. | System |
| [**HU016**](#hu016---institutional-and-legal-information) | Institutional and Legal Information | Access to policies, cookies, and project data. | System |

---

## Category: Authentication and Access

### HU001 - Registration and Login

| *Element* | *Description* |
| :--- | :--- |
| Registration and Login | As a guest, I want to register and log in to access my profile and save my favorite sites. |
| *Acceptance Criteria* | - Registration with name, unique email address, and password.<br>- Secure login with JWT/Sanctum token issuance.<br>- The user can log out by invalidating the token.<br>- Access to personal profile after authentication. |

<img width="471" height="774" alt="image" src="https://github.com/user-attachments/assets/eff89e60-a359-4a86-9ae5-ac9dc302101a" />
<img width="475" height="597" alt="image" src="https://github.com/user-attachments/assets/8c7876bd-ff7d-4be9-97fd-b48a069eeaa3" />

| Criterion | Review |
| :--- | :--- |
| Independent | Can be developed and tested without depending on venue management. |
| Negotiable | Additional profile fields can be adjusted based on database availability. |
| Valuable | It is the foundation for user customization and security. |
| Quantifiable | Clearly defined API and frontend requirements. |
| Small | Can be implemented in a single authentication sprint. |
| Testable | Verifiable through login, registration, and logout tests. |

---

### HU002 - Password Recovery

| *Element* | *Description* |
| :--- | :--- |
| Reset Access | As a user, I want to regain access to the system if I forgot my password using a secure method. |
| *Acceptance Criteria* | - "Forgot my password" link on the login screen.<br>- Email sent with a unique, temporary token.<br>- Password change form with complexity validations.<br>- Success notification upon completion of the process. |

<img width="469" height="576" alt="image" src="https://github.com/user-attachments/assets/17bc62ac-a1cd-42a8-bb3b-bb8ecd0ce968" />

| Criterion | Review |
| :--- | :--- |
| Independent | Requires HU001 but operates modularly in the backend. |
| Negotiable | The token expiration time is adjustable. |
| Valuable | Crucial for user retention and account security. |
| Estimable | Based on email service integration (Mailtrap/SMTP). |
| Small | Specific authentication module. |
| Testable | Verifiable by sending an email and successfully changing the password. |

---

## Category: Navigation and Search

### HU003 - Exploration of Ecotourism Destinations

| *Element* | *Description* |
| :--- | :--- |
| Site View | As a user, I want to see a list of ecotourism sites in Risaralda with their photos and descriptions. |
| *Acceptance Criteria* | - List of cards including an image, title, and short description.<br>- Display of categories for each site.<br>- Access to full details of the location upon clicking. |

<img width="580" height="715" alt="image" src="https://github.com/user-attachments/assets/10a0d55f-5dcb-419f-a19a-85031b1f661e" />



| Criterion | Review |
| :--- | :--- |
| Standalone | Can be developed using static data or API mockups. |
| Negotiable | The card design and pagination are adjustable. |
| Valuable | This is the platform’s core discovery functionality. |
| Estimable | Based on the number of UI components and query services. |
| Small | The basic listing is functional and concise. |
| Testable | Verifiable by correctly loading images and text from the database. |

---

### HU004 - Filters by Category

| *Item* | *Description* |
| :--- | :--- |
| Search Filters | As a user, I want to filter sites by category to quickly find what I'm looking for. |
| *Acceptance Criteria* | - Dynamic filters based on actual categories (Glamping, Hiking, etc.).<br>- Instant refresh of the list when selecting categories.<br>- Optimal performance on mobile devices. |

<img width="695" height="456" alt="image" src="https://github.com/user-attachments/assets/7cc5e16d-50d9-4fc3-99dd-ed7c9a79ba79" />
<img width="1008" height="361" alt="image" src="https://github.com/user-attachments/assets/bea444d9-bc6b-4038-972e-aa433b72e51c" />



| Criterion | Review |
| :--- | :--- |
| Independent | Depends on the list of sites but is developed as a separate logical module. |
| Negotiable | The selection method (checkboxes, buttons, etc.) may vary. |
| Valuable | Drastically improves the user's search experience. |
| Estimable | Measured by the number of categories and the filtering logic on the frontend. |
| Small | Specific functionality limited to search. |
| Testable | Verifiable by filtering by categories and checking the results. |

---

### HU005 - Interactive Map and Geolocation

| *Element* | *Description* |
| :--- | :--- |
| Geographic Location | As a user, I want to view locations on an interactive map to plan my route. |
| *Acceptance Criteria* | - Interactive map (Leaflet) with markers for each destination.<br>- Informative popups when clicking on the markers.<br>- Smooth zoom and scroll functions. |

<img width="1264" height="549" alt="image" src="https://github.com/user-attachments/assets/dd6ff0ed-a2c9-4825-a9b8-898c9ad21903" />



| Criterion | Review |
| :--- | :--- |
| Standalone | Map module independent of list navigation. |
| Negotiable | The map provider and icon style may change. |
| Valuable | Provides a geographic dimension necessary for tourism. |
| Estimable | Based on the complexity of integrating the map library. |
| Minor | Limited to basic display and positioning. |
| Testable | Verifiable by checking the accuracy of markers on the map. |

---

## Category: Interaction and Community

### HU006 - Save Favorite Places

| *Element* | *Description* |
| :--- | :--- |
| My Wishlist | As a registered user, I want to save places to a favorites list for my next adventure. |
| *Acceptance Criteria* | - Favorite button (heart) available on cards and detail view.<br>- Persistent state linked to the user's account.<br>- Dedicated section in the user dashboard to view favorites.<br>- Option to remove a favorite with a single click. |

<img width="672" height="492" alt="image" src="https://github.com/user-attachments/assets/bb10dfa9-ebe2-4a22-b2b3-41faa59bba3d" />

| Criterion | Review |
| :--- | :--- |
| Independent | Developed after authentication and the location catalog. |
| Negotiable | The location of the favorite button on the interface is flexible. |
| Valuable | Improves retention and facilitates planning for tourists. |
| Estimable | Based on API services for favorites and status updates in the UI. |
| Minor | Simple status management linked to the user ID. |
| Testable | Verifiable by saving a location and checking that it appears in the panel. |

---

### HU007 - Ratings and Reviews

| *Element* | *Description* |
| :--- | :--- |
| Review System | As a registered tourist, I want to rate and leave comments on the places I visited. |
| *Acceptance Criteria* | - Star rating (1 to 5).<br>- Form for text comments.<br>- Public display of average rating.<br>- Allowed only for authenticated users. |

<img width="971" height="830" alt="Screenshot 2026-02-10 081013" src="https://github.com/user-attachments/assets/2a3ebc4b-f1ef-463e-8ee6-cc4c8fc7b51c" />

| Criterion | Review |
| :--- | :--- |
| Independent | Takes place after authentication and location details are provided. |
| Editable | The review fields and star rating layout are editable. |
| Valuable | Builds trust within the community and guides other travelers. |
| Valuable | Measurable via form components and the review API. |
| Small | Modular and concise functionality. |
| Testable | Verifiable by publishing and viewing a new review. |

---

### HU008 - Virtual Assistant (AI Chatbot)

| *Element* | *Description* |
| :--- | :--- |
| AI Assistant | As a user, I want to interact with a chatbot to resolve questions about a specific destination. |
| *Acceptance Criteria* | - Chat available on each destination's detail page.<br>- Responses based on technical information about the location.<br>- Smooth and user-friendly interface. |

<img width="1147" height="717" alt="image" src="https://github.com/user-attachments/assets/ea89264c-3b41-496e-acb0-cc5458700885" />

| Criterion | Review |
| :--- | :--- |
| Independent | Module that consumes an external AI service (Gemini). |
| Negotiable | The tone of the response and the base prompt can be fine-tuned. |
| Valuable | Technological differentiator offering 24/7 support. |
| Estimable | Based on AI API integration and message history. |
| Small | Implemented as a chat component within the detail view. |
| Testable | Verifiable by asking questions and receiving coherent answers. |

---

## Category: Administration and Management

### HU009 - Review Moderation

| *Element* | *Description* |
| :--- | :--- |
| Content Monitoring | As an administrator, I want to moderate reviews to ensure that feedback is constructive and respectful. |
| *Acceptance Criteria* | - List of reported or recent reviews.<br>- Option to hide inappropriate reviews.<br>- The user who posted the comment receives a notification if their comment is hidden. |

<img width="703" height="222" alt="image" src="https://github.com/user-attachments/assets/4e5d970a-a590-4d22-b664-328a17166579" />
<img width="726" height="122" alt="image" src="https://github.com/user-attachments/assets/c1bf37e6-3ed4-4347-a0ac-d52c340fd39d" />




| Criterion | Review |
| :--- | :--- |
| Independent | Developed after the comment system. |
| Negotiable | Reasons for rejecting comments can be predefined or open-ended. |
| Valuable | Maintains the integrity and quality of the platform's content. |
| Reliable | Based on database actions and notification triggers. |
| Minor | Specific functionality of the admin panel. |
| Testable | Verifiable by hiding a review and checking that it does not appear on the venue's profile. |

---

### HU010 - Management Panel

| *Element* | *Description* |
| :--- | :--- |
| Control Dashboard | As an administrator, I want to manage users to maintain the quality of the platform. |
| *Acceptance Criteria* | - Complete list of users and roles.<br>- Option to hide inappropriate comments.<br>- Approval of applications from new tourism partners. |

<img width="1000" height="294" alt="image" src="https://github.com/user-attachments/assets/b3d87d7d-e950-4bcb-8f07-678b6d3758fa" />
<img width="966" height="140" alt="image" src="https://github.com/user-attachments/assets/176bc420-04b2-4e29-af62-10efa7e76d3e" />
<img width="609" height="264" alt="image" src="https://github.com/user-attachments/assets/370a1e9a-5069-4779-b64f-55afe5fa6da4" />






| Criterion | Review |
| :--- | :--- |
| Independent | Developed as a privileged access within the system. |
| Negotiable | The metrics displayed on the dashboard may change. |
| Valuable | Vital for site maintenance and governance. |
| Estimable | Based on the number of tables and administrative actions. |
| Small | Can be implemented in modules (users -> comments -> members). |
| Testable | Verifiable by performing moderation actions and observing the resulting changes. |

---

### HU011 - Location Management and Image Optimization

| *Element* | *Description* |
| :--- | :--- |
| Destination Publication | As a member or administrator, I want to create and edit locations by uploading multiple optimized images. |
| *Acceptance Criteria* | - Form with multiple fields (difficulty, coordinates, season).<br>- Upload of up to 10 photos with previews.<br>- Automatic image compression (frontend/backend).<br>- Selection of a main image for the gallery. |

<img width="824" height="874" alt="image" src="https://github.com/user-attachments/assets/1fd9d276-6598-4bae-941f-212c1db2c759" />
<img width="836" height="344" alt="image" src="https://github.com/user-attachments/assets/0299a670-2931-4575-9666-79985db10b50" />

| Criterion | Review |
| :--- | :--- |
| Independent | Essential CRUD for content creation. |
| Negotiable | Required vs. optional fields can be adjusted. |
| Valuable | Allows for efficient scaling of platform content. |
| Estimable | Based on the complexity of file uploads and validation rules. |
| Small | Modularized by sections (basic data, location, photos). |
| Testable | Verifiable by creating a page and viewing the optimized images on the site. |

---

### HU012 - Visit Statistics

| *Element* | *Description* |
| :--- | :--- |
| Platform Metrics | As an administrator, I want to view statistics on the most visited sites and comments. |
| *Acceptance Criteria* | - Dashboard with visit graphs/statistics.<br>- Filters by category and popularity.<br>- Recent comments section. |

<img width="1436" height="376" alt="image" src="https://github.com/user-attachments/assets/6f953d06-98bf-4444-8a4c-7f0348c27189" />

| Criterion | Review |
| :--- | :--- |
| Standalone | Can be developed as a data visualization module. |
| Customizable | Metrics and visualization formats can be adapted. |
| Valuable | Provides data for strategic decision-making. |
| Quantifiable | Clear definition of metrics and workflows. |
| Small | Limited and modular functionality. |
| Testable | Testing with real or simulated data. |

---

## Category: System and Accessibility

### HU013 - Notifications

| *Element* | *Description* |
| :--- | :--- |
| Custom Notifications | As a registered user, I want to receive notifications about my membership application. |
| *Acceptance Criteria* | - Ability to close the notification.<br>- Sent via email or push notification.<br>- Relevant and clear content. |

<img width="431" height="228" alt="image" src="https://github.com/user-attachments/assets/4eeb4dc6-4e4d-4788-b57f-d44c6ecc60fe" />

| Criterion | Review |
| :--- | :--- |
| Independent | Operates in a modular manner. |
| Negotiable | Channels and format can be adapted. |
| Valuable | Keeps users informed. |
| Valuable | Clear definition of triggers and formats. |
| Minor | Implementation by notification type. |
| Testable | Sending and receiving tests on each channel. |

---

### HU014 - Multi-platform (Web and Mobile)

| *Element* | *Description* |
| :--- | :--- |
| Multiplatform (Web and Mobile) | As a user, I want to access the service from both the web and the mobile app for greater convenience. |
| *Acceptance Criteria* | - Key features available on both platforms.<br>- Synchronization of data and actions.<br>- Responsive design.<br>- Testing on different devices. |

<img width="348" height="753" alt="image" src="https://github.com/user-attachments/assets/fd8e9e4c-fc06-44dc-96a9-d1221c0f3308" />

| Criterion | Review |
| :--- | :--- |
| Independent | Parallel web and mobile development. |
| Negotiable | Level of feature parity may vary. |
| Valuable | Increases convenience and reach. |
| Estimable | Based on defined modules and features. |
| Small | Can be divided by environment (web/app). |
| Testable | Testing on browsers and operating systems. |

---

### HU015 - Accessibility and Inclusion

| *Element* | *Description* |
| :--- | :--- |
| Accessibility and Inclusion | As a user with a disability, I want the platform to be accessible and easy to navigate. |
| *Acceptance Criteria* | - Compatible with screen readers.<br>- Adequate color contrast.<br>- Alternative text for images. |

<img width="477" height="441" alt="image" src="https://github.com/user-attachments/assets/c9028d43-a58c-4c9a-96be-f3744b968448" />

| Criterion | Review |
| :--- | :--- |
| Independent | Can be implemented in parallel with other features. |
| Negotiable | Technical details can be adjusted while maintaining accessibility. |
| Valuable | Ensures access for all users. |
| Quantifiable | Based on WCAG standards. |
| Minor | Scope limited to accessibility guidelines. |
| Testable | Verifiable using automated tools and user testing. |

---

### HU016 - Institutional and Legal Information

| *Element* | *Description* |
| :--- | :--- |
| Basic and Legal Information | As a user, I want to access the platform’s institutional and legal information to learn about its policies and the people in charge. |
| *Acceptance Criteria* | - Footer with links to: About Us, Terms and Conditions, and Privacy Policy.<br>- "About Us" section with the project's mission, vision, and objectives.<br>- Cookie consent banner upon first visit.<br>- Legible static text pages compliant with Habeas Data regulations. |

<img width="795" height="761" alt="image" src="https://github.com/user-attachments/assets/6443d4e3-50fb-439d-8507-4621fb8efe91" />
<img width="709" height="879" alt="image" src="https://github.com/user-attachments/assets/a1f8e82e-9a14-4c1f-962b-74fd89f15f3d" />
<img width="718" height="895" alt="image" src="https://github.com/user-attachments/assets/67ea47ac-8ebe-4d26-86ce-8576f3997d46" />


| Criterion | Review |
| :--- | :--- |
| Independent | Can be developed without relying on the dynamic site catalog. |
| Negotiable | Legal texts can be adjusted by the legal team. |
| Valuable | Builds trust and complies with legal data protection requirements. |
| Estimable | Simple content requirements and static UI. |
| Small | Static, informational page module. |
| Testable | Verifiable by navigating to the footer and accepting the cookie banner. |

---
*Validated User Stories for the EcoAventura Project - 2026*
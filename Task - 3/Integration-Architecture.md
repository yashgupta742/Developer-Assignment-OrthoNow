# OrthoNow CRM Integration Architecture

## End-to-End Integration

The consultation landing page will submit user details (Name, Phone Number, and Clinic Preference) through a secure backend API. The backend will first check whether the submitted phone number already exists in HubSpot because HubSpot performs deduplication primarily using email, not phone numbers. A custom search using the CRM Search API will be implemented to find an existing contact based on the phone number.

If the phone number exists, the existing contact will be updated with the latest information. Otherwise, a new contact will be created.

The following properties will be stored:

- Name
- Phone Number
- Clinic Preference
- Source = Google Ads - Consultation Landing Page
- Lead Status = New Enquiry

After HubSpot successfully creates or updates the contact, the backend will trigger Karix WhatsApp Business API to send a confirmation message to the patient. This message should be delivered within two minutes.

Finally, Google Ads Conversion Tracking will be triggered using the consultation_form_submitted event through Google Tag Manager and GA4 Conversion Import.

## Technology Stack

- Landing Page: HTML, CSS, Vanilla JavaScript
- Tracking: Google Tag Manager (GTM)
- Analytics: Google Analytics 4 (GA4)
- CRM: HubSpot CRM Search API + Contacts API
- WhatsApp: Karix WhatsApp Business API
- Backend: Node.js REST API
- Conversion Tracking: Google Ads Conversion Import via GA4

## Biggest Failure Point

The biggest failure point is duplicate contacts because HubSpot does not automatically deduplicate contacts using phone numbers. To solve this, every form submission first searches HubSpot using the phone number. If a contact exists, it is updated instead of creating a duplicate.

## WhatsApp SLA Monitoring

The two-minute SLA can fail due to API downtime, network failures, or queue delays. To monitor this, every API request and response should be logged. Failed requests should automatically retry using exponential backoff, and alerts should be sent through monitoring tools such as Slack or email if message delivery exceeds two minutes.
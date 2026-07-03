# OrthoNow GTM Event Tracking Schema

## Objective

The objective of this tracking implementation is to measure all important user interactions across the OrthoNow website using Google Tag Manager (GTM) and Google Analytics 4 (GA4).

---

## GTM Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|------------|-------------|---------------|-----------------------|
| page_view | Page View | page_title, page_url, page_type | Pages & Screens |
| clinic_page_view | Page View | clinic_location, city, page_url | Clinic Performance |
| booking_step_complete | Custom Event | step_number, step_name, clinic_location | Funnel Exploration |
| booking_completed | Custom Event | booking_id, clinic_location, specialty | Conversions |
| call_now_click | Click | phone_number, clinic_location, page_type | Engagement |
| whatsapp_click | Click | clinic_location, page_type, device_type | Engagement |
| patient_guide_download | Link Click | file_name, guide_name, download_type | Downloads |
| blog_scroll | Scroll Depth | article_title, scroll_percentage, category | Engagement |
| consultation_form_submitted | Form Submit | patient_name, phone_number, clinic_preference | Conversions |

---

## Booking Funnel

### Step 1

```json
{
  "event":"booking_step_complete",
  "step_number":1,
  "step_name":"location_specialty_selected",
  "clinic_location":"Indiranagar",
  "specialty":"Knee Pain"
}
```

### Step 2

```json
{
  "event":"booking_step_complete",
  "step_number":2,
  "step_name":"patient_details_entered",
  "patient_name":"Rahul Sharma",
  "phone_number":"9876543210",
  "preferred_date":"2026-07-10"
}
```

### Step 3

```json
{
  "event":"booking_completed",
  "booking_id":"BK10245",
  "clinic_location":"Indiranagar",
  "specialty":"Knee Pain",
  "booking_status":"Confirmed"
}
```

---

## Google Ads Conversion

**consultation_form_submitted**

Reason: This is the highest-intent conversion because the user has completed the consultation request form. It is the best event for Google Ads optimization.
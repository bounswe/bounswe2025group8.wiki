# 🛠️ Feature: Update Assistance Request

This scenario describes how a registered user can update the details of a previously submitted assistance request on the Neighborhood Assistance Board platform.

---

## 🎭 Actor

**Registered User**: Aylin T.  
- **Age**: 34  
- **Location**: Istanbul, Türkiye  
- **Job**: Social Worker  
- **Goal**: Aylin originally requested help organizing an elderly care seminar. She later realizes she needs to update the **location** and **number of volunteers**.

---

## ✅ Preconditions

- Aylin is logged into the Neighborhood Assistance Board platform.
- Aylin has previously posted an assistance request.

---

## 🧭 Main Flow (Steps)

1. Aylin navigates to her **"My Requests"** section from the dashboard.
2. She selects the specific request titled **"Help Organizing Elderly Care Seminar"**.
3. She clicks the **"Edit"** button to modify the request.
4. Aylin updates the following fields:
    - **Location**: from _"Bogazici University North Campus"_ → _"Bogazici University Kandilli Campus"_
    - **Number of Volunteers**: from _2_ → _3_
5. Aylin reviews the updated request details.
6. She clicks the **"Save Changes"** button.
7. The system:
    - Validates the updated information.
    - Updates the request in the database.
    - Displays a **success confirmation** message.

---

## ❗ Alternative Flows

- **[A1] Missing Location**  
  - If the new location field is left empty, the system prompts:  
    _“Location cannot be empty.”_

- **[A2] Update Failure**  
  - If the update fails due to a server issue, the system displays:  
    _“Update failed. Please try again.”_

---

## 🧾 Postconditions

- Aylin’s assistance request reflects the updated **location** and **number of volunteers**.
- Volunteers browsing the request will now see the updated details.

---

## 📌 Notes

- This scenario supports **Requirement 1.1.3.4**.
- Update functionality should be available **only to the original request creator** and within editable status (e.g., not expired or already fulfilled).
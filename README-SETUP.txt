SALARY & BUDGET PLANNER v40

DEPLOYMENT
1. Extract this ZIP and upload/replace all files in the same GitHub Pages repository.
2. Commit the changes and wait for GitHub Pages to publish.
3. Open the app and sign in with your existing account.
4. Existing accounts retain their planner data. New accounts complete the initial setup.

PASSWORD RESET
1. On the sign-in screen, enter your account email address.
2. Select Forgot password?.
3. Open the password reset email and follow its link.
4. Enter and confirm a new password in the planner, then sign in again.

SUPABASE AUTH CONFIGURATION (REQUIRED)
In Supabase Dashboard, open Authentication > URL Configuration.
Add the exact deployed GitHub Pages app URL to Redirect URLs, including its path
(e.g. https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/). If you use a custom
domain, add that deployed app URL too. The reset email redirects to the current
app URL with ?reset-password=1. The redirect URL must be allow-listed or Supabase
may reject the reset request or redirect to an unexpected page.
Keep the existing Supabase project URL, publishable key, tables, policies and
Realtime settings. No SQL changes are required. Never put a service-role key in
browser code.

WHAT'S UPDATED IN v40
- Added Forgot password? to the sign-in screen.
- Added email-based password reset using Supabase Auth.
- Added a new-password and confirm-password form for the recovery link.
- Validates a minimum of 8 characters and matching password entries.
- Displays success and error messages and returns the user to sign-in after update.
- Preserves the existing Salary Planner v37 features and data structure.


PHASE 1: RTO & ATTENDANCE PLANNER
- Added a dedicated RTO & Attendance tab.
- Monthly RTO target defaults to 12 days and can be adjusted.
- Select scheduled workdays as RTO, WFH, or Flexi (4.5 hours WFH + 4.5 hours office).
- Rest days follow the saved weekly work schedule and cannot be selected as attendance days.
- Monthly totals show selected RTO, remaining target, WFH and Flexi days.
- Attendance selections and RTO target are included in the existing Supabase planner_state cloud sync.
- Existing salary, benefits, expense, cutoff and payroll history structures remain unchanged.


PHASE 1 REVISION: MANUAL ATTENDANCE TYPES
- Removed fixed RTO day and fixed RTO schedule controls from General Information and first-time setup.
- Attendance is selected manually per date as RTO, Work from home, or Flexible.
- The same attendance type tabs are available inside each payroll cutoff's Daily attendance calendar.
- Selected dates are highlighted in the calendar and shared with the RTO & Attendance calendar.
- RTO & Attendance calendar now follows the visual calendar layout used in Holiday & Pay Settings.
- Manual attendance selections remain part of the existing Supabase planner_state sync.

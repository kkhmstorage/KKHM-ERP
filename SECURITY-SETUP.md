# Secure login setup (ഡാറ്റാബേസ് സുരക്ഷിതമാക്കൽ)

ഈ മാറ്റത്തിന് ശേഷം പാസ്‌വേഡുകൾ ഡാറ്റാബേസിൽ ഉണ്ടാകില്ല; Firebase Authentication ആണ് അവ സൂക്ഷിക്കുക. ലോഗിൻ ചെയ്യാത്ത ആർക്കും ഡാറ്റ വായിക്കാനോ മാറ്റാനോ കഴിയില്ല. രക്ഷിതാക്കൾക്ക് ഡാറ്റാബേസ് മാറ്റാൻ കഴിയില്ല; UTR, നേട്ടങ്ങൾ, ഫോട്ടോ എന്നിവ ഓഫീസിലേക്ക് അയക്കാൻ മാത്രം.

ലോഗിൻ സ്ക്രീൻ പഴയതുപോലെ തന്നെ: username / admission no. + password.

Console: https://console.firebase.google.com → project **kkhm-islamic-and-arts-college**. Steps 1-2 need the Owner of the project.

## Step 0 — Backup

Firestore Database → `erp_system` → `database`. Before starting, log in to the app as admin and keep a copy (Settings → any existing export), or ask Claude to add a "Download backup" button. Do not skip this.

## Step 1 — Turn on Email/Password login

1. **Build → Authentication → Get started**.
2. **Sign-in method → Email/Password → Enable → Save**. (Leave "Email link" off.)

## Step 2 — Make the first admin account (by hand, once)

1. **Authentication → Users → Add user**
   - Email: `admin@kkhm-erp.app`
   - Password: a strong password (at least 6 characters). This is the new admin password.
   - Copy the **User UID** shown in the list.
2. **Firestore Database → Start collection** `roles` → Document ID: *paste the UID* → fields:

   | field | type | value |
   | --- | --- | --- |
   | role | string | admin |
   | type | string | staff |
   | refId | string | admin |
   | key | string | admin |
   | name | string | System Administrator |
   | admNo | string | *(empty)* |
   | mustChange | boolean | false |
   | v | number | 1 |

3. **Start collection** `accounts` → Document ID: `admin` → field `v` (number) = `1`.

(If the admin username in the app is not `admin`, use that username, lower-case, in `key`, `refId`, the email and the `accounts` document id.)

## Step 3 — Publish the change-over rules

**Firestore Database → Rules** → delete everything → paste all of `firestore.transition.rules` → **Publish**.

The app keeps working exactly as before for everyone; only the new parts are protected.

## Step 4 — Create everyone's accounts (in the app)

1. Log in as `admin` with the password from Step 2.
2. **Users & Passwords** → the yellow **Secure login** panel → **Create missing accounts**.
3. Keep the page open. At the end an Excel file **KKHM_New_Logins_<date>.xlsx** downloads with each person's first password. Keep it safe; it is not stored anywhere else.
   - Parents: `kkhm` + admission no. (e.g. `kkhm1234`). They must choose a new password at first login.
   - Staff and teachers: a new random password (like `kk-7hq2m9xa`). Their old passwords were stored openly and some are the defaults written in the app's code, so they are not reused. Give each person their new password privately.
4. Firebase may stop it after many accounts ("wait about an hour"). Press the button again later; it continues.
5. Test: log in once as a parent, a teacher and a mentor with the new passwords.

## Step 5 — Finish

1. In the panel press **Finish setup**. Stored passwords are removed from the database and the old login stops.
2. **Firestore Database → Rules** → paste all of `firestore.rules` → **Publish**.

Now nobody without a login can read or change anything.

## Later

- New student / teacher / staff: Users & Passwords → **Create missing accounts**.
- Forgot password: Users & Passwords → **Reset** (parent gets `kkhm` + admission no. again) or **Change**.
- Parents' achievements and photos appear after the admin next opens the app.
- UPI payments sent by parents appear in **Fee Office → Online**.

## Still to do later (not in this change)

Every logged-in person (including parents) can still read the whole college database, because it is one document. Splitting it so a parent sees only their own child is the next step.

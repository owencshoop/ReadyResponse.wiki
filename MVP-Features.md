# Ready Response MVP Features

## New account creation, login, log out, and guest/demo log in
* Users can sign up, log in, and log out.
* Users can use a demo log-in to try the site.
* Users can only access splash/login/sign up when not logged in.
* Upon login User will be redirected to the home page.

## 1. Addresses (CRUD)
* Logged-in users can create addresses.
* Logged-in users can view all addresses.
* Logged-in users can update the owner information of an address.
* Logged-in users can delete any address other than the 3 seed addresses.

## 2. Inspections (CRUD)
* Logged-in users can create an inspection for any address.
* Logged-in users can read any past inspection for an address.
* Logged-in users can update any past inspection for an address.
* Logged-in users can delete any past inspection for an address.

## 3. Address Plans/Images (CRD)
* Logged-in users can create/upload plans/images for addresses.
* Logged-in users can read all plans/images for addresses.
* Logged-in users can delete plans/images for addresses.

## 4. Inspection Images (CRD)
* Logged-in users can create/upload images for failed inspection questions.
* Logged-in users can view images for failed inspection questions.
* Logged-in users can remove images for failed inspection questions by editing the inspection and changing the response to 'PASS'.

# Bonus Features
## 5. Google API Address Validation
* All addresses and validated/updated by the Google API Address Validator before being sent to the database.
* Validation errors from the Google API Address Validator are displayed to the user prior to database submission.

## 6. Google Maps API Integrations
* Logged-in users can view the integrated overhead satellite map and google street view when viewing addresses.

## 7. AWS Photo Upload (CRD)
* Logged-in users can upload photos/plans for an address via AWS.
* Logged-in users can read photos/plans for each address.
* Logged-in users can delete photos/plans for each address.
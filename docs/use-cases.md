1. Guest (Unauthenticated User)

UC-1.1: Generate a trial recipe

    Flow: The guest enters ingredients or wishes into the input field and clicks the generate button. The system checks the attempt counter (below the limit of 1–3) and returns dish suggestions.

    Error / Limit: The input field is empty — highlight the field and prompt the user to enter at least one ingredient. The attempt limit is reached — block generation and display a modal prompting the user to sign up.

UC-1.2: Attempt to open "Fridge" or "History"

    Flow: The guest clicks the Fridge or History icon in the bottom bar. The system opens a modal: "Available after registration" with a button to create an account.

UC-1.3: Sign Up

    Flow: The guest clicks Sign Up, enters an email/username and password. The system creates the account, optionally transfers recent trial queries, and upgrades the user to Registered.

    Error: The email is already taken or the password is too short — show a hint without clearing the form.

UC-1.4: Sign In

    Flow: The guest clicks Sign In, enters their credentials, and lands on their profile with their saved fridge.

2. Registered User
   (Includes Guest access without the trial generation limit)

UC-2.1: Manage "Fridge" (Add / Remove ingredients)

    Flow: The user opens Fridge, adds new ingredients (with or without quantities) or removes used-up ones. The list is saved to the database.

UC-2.2: Generate a dish from "Fridge" ingredients

    Flow: The user opens Fridge, checks the desired ingredients (or clicks "Select all"), and triggers recipe generation. The system inserts the selected ingredients into the prompt and returns dishes.

    Alternative: The user combines fridge items with extra wishes typed manually into the input field.

UC-2.3: Generate a dish from a free-form prompt (unlimited)

    Flow: The user enters ingredients or wishes into the input field (without the 1–3 trial limit) and receives dish options.

UC-2.4: View and reuse a recipe from "History"

    Flow: The user opens History, sees past generations with dates, reopens any recipe, or deletes unwanted entries.

UC-2.5: Subscribe to VIP

    Flow: The user clicks the upgrade to VIP button, selects a plan, and completes payment. The account status updates to VIP.

3. VIP User (Subscribed)(Includes all Registered User flows plus the following:)

UC-3.1: Check availability of missing ingredients in stores

    Flow: On a selected recipe card, the system compares required ingredients against Fridge, identifies missing items, and checks their availability in nearby stores.

UC-3.2: Find the most optimal store

    Flow: Based on the missing ingredients list, the system compares stores by criteria (all items in stock at one place / lowest total price / distance) and recommends the best option with a shopping list.

    Error: No single store has 100% of the items — the system suggests the store with the highest coverage and flags items to buy separately.

UC-3.3: Manage subscription

    Flow: The VIP user can check the next billing date or cancel auto-renewal in profile settings.

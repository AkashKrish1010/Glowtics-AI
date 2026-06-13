# 🧪 Glowtics Unified Test Verification Dashboard
This dashboard presents the consolidated test results verified from the completed test execution reports for the Website, Mobile App, and Backend.

## 🌐 Website E2E Test Suite Summary (glowtics-ai-coach)
| Metric | Value |
|---|---|
| **Test Suite** | Glowtics Web App — Full E2E Workflow |
| **Total Test Cases** | 154 |
| **Passed** | ✅ 154 |
| **Failed** | ❌ 0 |
| **Pass Rate** | **100%** |
| **Duration** | 257.26 sec |
| **Timestamp** | 2026-06-11T07:26:39.220Z |


## 📱 Mobile E2E Test Suite Summary (GlowTics Appium)
| Metric | Value |
|---|---|
| **Test Suite** | Glowtics Android App — Appium E2E Automation Testing |
| **Total Test Cases** | 47 |
| **Passed** | ✅ 47 |
| **Failed** | ❌ 0 |
| **Pass Rate** | **100%** |
| **Duration** | 45.6 sec |
| **Timestamp** | 2026-06-12T06:27:08.743Z |


## 🛡️ Backend Security Verification Summary (GlowTics/server)
| Metric | Value |
|---|---|
| **Test Suite** | Glowtics Backend — Security Vulnerability Assessment (Post-Fix) |
| **Total Test Cases** | 102 |
| **Passed** | ✅ 102 |
| **Failed** | ❌ 0 |
| **Pass Rate** | **100%** |
| **Risk Rating** | 🏷️ **LOW (All findings remediated)** |
| **Scope** | `server.js (Express.js + MongoDB + Gemini AI)` |
| **Timestamp (Audit Date)** | 2026-06-12T05:45:33.963Z |


### 🌐 Website Test Cases Detail Breakdowns
<details><summary>Click to view all Website Test Cases (154 tests)</summary>

| No. | Category | Test Name | Status |
|---|---|---|---|
| 1 | Onboarding | `Verify onboarding title is Glowtics` | ✅ PASSED |
| 2 | Onboarding | `Verify onboarding description is correct` | ✅ PASSED |
| 3 | Onboarding | `Verify name input placeholder text is correct` | ✅ PASSED |
| 4 | Onboarding | `Verify Get Started button is disabled when name is empty` | ✅ PASSED |
| 5 | Onboarding | `Verify Get Started button is disabled when name is whitespace only` | ✅ PASSED |
| 6 | Onboarding | `Verify Get Started button enables after entering name` | ✅ PASSED |
| 7 | Onboarding | `Verify completing onboarding navigates to Home with user greeting` | ✅ PASSED |
| 8 | Navigation | `Verify bottom nav contains 5 tab buttons` | ✅ PASSED |
| 9 | Navigation | `Verify clicking Home tab navigates to correct tab section` | ✅ PASSED |
| 10 | Navigation | `Verify clicking Analyze tab navigates to correct tab section` | ✅ PASSED |
| 11 | Navigation | `Verify clicking Reports tab navigates to correct tab section` | ✅ PASSED |
| 12 | Navigation | `Verify clicking Nutrition tab navigates to correct tab section` | ✅ PASSED |
| 13 | Navigation | `Verify clicking Profile tab navigates to correct tab section` | ✅ PASSED |
| 14 | Navigation | `Verify tab state is persisted when refreshing the page` | ✅ PASSED |
| 15 | Navigation | `Verify clicking Start Scan on empty home page redirects to Analyze tab` | ✅ PASSED |
| 16 | Navigation | `Verify clicking Analyze routine reminder redirects to Analyze tab` | ✅ PASSED |
| 17 | Analyze - Skin Care | `Verify Skin Care category tab is active by default` | ✅ PASSED |
| 18 | Analyze - Skin Care | `Verify Skin Photo upload section is visible` | ✅ PASSED |
| 19 | Analyze - Skin Care | `Verify Skin Photo upload zone is marked as Required` | ✅ PASSED |
| 20 | Analyze - Skin Care | `Verify Open Live Camera button is visible` | ✅ PASSED |
| 21 | Analyze - Skin Care | `Verify remaining steps list shows upload alert initially` | ✅ PASSED |
| 22 | Analyze - Skin Care | `Verify remaining steps list displays skin questions initially` | ✅ PASSED |
| 23 | Analyze - Skin Care | `Verify uploading skin photo removes upload step from remaining steps` | ✅ PASSED |
| 24 | Analyze - Skin Care | `Verify uploading skin photo displays Clear option` | ✅ PASSED |
| 25 | Analyze - Skin Care | `Verify clicking clear button on skin photo resets upload zone` | ✅ PASSED |
| 26 | Analyze - Skin Care | `Verify skin photo preview image displays correctly after upload` | ✅ PASSED |
| 27 | Analyze - Skin Care | `Verify answering skin question 1 removes it from remaining steps` | ✅ PASSED |
| 28 | Analyze - Skin Care | `Verify answering skin question 2 removes it from remaining steps` | ✅ PASSED |
| 29 | Analyze - Skin Care | `Verify answering skin question 3 removes it from remaining steps` | ✅ PASSED |
| 30 | Analyze - Skin Care | `Verify answering skin question 4 removes it from remaining steps` | ✅ PASSED |
| 31 | Analyze - Skin Care | `Verify answering skin question 5 removes it from remaining steps` | ✅ PASSED |
| 32 | Analyze - Skin Care | `Verify selecting brand checkbox for Face Wash opens brand input` | ✅ PASSED |
| 33 | Analyze - Skin Care | `Verify typing brand name preserves the entered option value` | ✅ PASSED |
| 34 | Analyze - Skin Care | `Verify selecting brand checkbox for Serum opens brand input` | ✅ PASSED |
| 35 | Analyze - Skin Care | `Verify selecting brand checkbox for Moisturizer opens brand input` | ✅ PASSED |
| 36 | Analyze - Skin Care | `Verify Analyze Now button is disabled until all requirements are met` | ✅ PASSED |
| 37 | Analyze - Skin Care | `Verify Analyze Now button is enabled when all skin requirements are met` | ✅ PASSED |
| 38 | Analyze - Hair Care | `Verify clicking Hair Care category tab opens Hair section` | ✅ PASSED |
| 39 | Analyze - Hair Care | `Verify Scalp / Hair Photo upload section is visible` | ✅ PASSED |
| 40 | Analyze - Hair Care | `Verify Scalp / Hair Photo upload zone is marked as Required` | ✅ PASSED |
| 41 | Analyze - Hair Care | `Verify Open Live Camera button is visible in Hair Care` | ✅ PASSED |
| 42 | Analyze - Hair Care | `Verify remaining steps list shows upload alert initially in Hair Care` | ✅ PASSED |
| 43 | Analyze - Hair Care | `Verify remaining steps list displays hair questions initially` | ✅ PASSED |
| 44 | Analyze - Hair Care | `Verify uploading hair photo removes upload step from remaining steps` | ✅ PASSED |
| 45 | Analyze - Hair Care | `Verify uploading hair photo displays Clear option` | ✅ PASSED |
| 46 | Analyze - Hair Care | `Verify clicking clear button on hair photo resets upload zone` | ✅ PASSED |
| 47 | Analyze - Hair Care | `Verify hair photo preview image displays correctly after upload` | ✅ PASSED |
| 48 | Analyze - Hair Care | `Verify answering hair question 1 removes it from remaining steps` | ✅ PASSED |
| 49 | Analyze - Hair Care | `Verify answering hair question 2 removes it from remaining steps` | ✅ PASSED |
| 50 | Analyze - Hair Care | `Verify answering hair question 3 removes it from remaining steps` | ✅ PASSED |
| 51 | Analyze - Hair Care | `Verify answering hair question 4 removes it from remaining steps` | ✅ PASSED |
| 52 | Analyze - Hair Care | `Verify answering hair question 5 removes it from remaining steps` | ✅ PASSED |
| 53 | Analyze - Hair Care | `Verify selecting brand checkbox for Shampoo opens brand input` | ✅ PASSED |
| 54 | Analyze - Hair Care | `Verify selecting brand checkbox for Conditioner opens brand input` | ✅ PASSED |
| 55 | Analyze - Hair Care | `Verify selecting brand checkbox for Hair Oil/Serum opens brand input` | ✅ PASSED |
| 56 | Analyze - Hair Care | `Verify Analyze Now button is disabled until all hair requirements are met` | ✅ PASSED |
| 57 | Analyze - Hair Care | `Verify Analyze Now button is enabled when all hair requirements are met` | ✅ PASSED |
| 58 | Analyze - Blood Analysis | `Verify clicking Blood Analysis category tab opens Blood section` | ✅ PASSED |
| 59 | Analyze - Blood Analysis | `Verify biomarkers guide card is visible with supported tests details` | ✅ PASSED |
| 60 | Analyze - Blood Analysis | `Verify Focus selector contains skin care and hair care focus toggles` | ✅ PASSED |
| 61 | Analyze - Blood Analysis | `Verify default Focus is set to Skin Care Focus` | ✅ PASSED |
| 62 | Analyze - Blood Analysis | `Verify clicking Hair Care Focus toggles active state` | ✅ PASSED |
| 63 | Analyze - Blood Analysis | `Verify Blood Report Document upload zone is visible` | ✅ PASSED |
| 64 | Analyze - Blood Analysis | `Verify Blood Report Document upload zone is marked as Required` | ✅ PASSED |
| 65 | Analyze - Blood Analysis | `Verify remaining steps list shows upload alert initially in Blood Analysis` | ✅ PASSED |
| 66 | Analyze - Blood Analysis | `Verify uploading blood report PDF file displays confirmation text` | ✅ PASSED |
| 67 | Analyze - Blood Analysis | `Verify uploading blood report removes step from remaining steps` | ✅ PASSED |
| 68 | Analyze - Blood Analysis | `Verify clicking clear button on blood report resets upload zone` | ✅ PASSED |
| 69 | Analyze - Blood Analysis | `Verify Analyze Now button is disabled until blood report is uploaded` | ✅ PASSED |
| 70 | Analyze - Blood Analysis | `Verify Analyze Now button is enabled when blood report is uploaded` | ✅ PASSED |
| 71 | Analyze Now & Mocking API | `Verify clicking Analyze Now executes and displays results` | ✅ PASSED |
| 72 | Analyze Now & Mocking API | `Verify results displays correct root cause content` | ✅ PASSED |
| 73 | Analyze Now & Mocking API | `Verify results displays recommended ingredients list` | ✅ PASSED |
| 74 | Analyze Now & Mocking API | `Verify results displays daily tip` | ✅ PASSED |
| 75 | Analyze Now & Mocking API | `Verify clicking view full report on success screen navigates to Reports tab` | ✅ PASSED |
| 76 | Daily Log Widget | `Verify sleep slider default value is set to 7` | ✅ PASSED |
| 77 | Daily Log Widget | `Verify sleep slider value updates on input change` | ✅ PASSED |
| 78 | Daily Log Widget | `Verify stress levels buttons rendering with 5 clickable circles` | ✅ PASSED |
| 79 | Daily Log Widget | `Verify clicking stress levels updates local selection color` | ✅ PASSED |
| 80 | Daily Log Widget | `Verify water intake selector renders initial 4 glasses` | ✅ PASSED |
| 81 | Daily Log Widget | `Verify clicking plus button increases water intake cups count` | ✅ PASSED |
| 82 | Daily Log Widget | `Verify clicking minus button decreases water intake cups count` | ✅ PASSED |
| 83 | Home Screen Widgets | `Verify Glow Score ring displays correct score when scan data exists` | ✅ PASSED |
| 84 | Home Screen Widgets | `Verify category subscores (Skin, Hair, Nutrition) render correctly` | ✅ PASSED |
| 85 | Home Screen Widgets | `Verify daily summary text description matches seeded data` | ✅ PASSED |
| 86 | Home Screen Widgets | `Verify routine reminder card displays correct message` | ✅ PASSED |
| 87 | Home Screen Widgets | `Verify insights list displays correct metrics and icons` | ✅ PASSED |
| 88 | Home Screen Widgets | `Verify recent activity list displays log information correctly` | ✅ PASSED |
| 89 | Nutrition | `Verify nutrition advice headline is displayed correctly` | ✅ PASSED |
| 90 | Nutrition | `Verify nutrient deficiency radar chart container exists` | ✅ PASSED |
| 91 | Nutrition | `Verify nutrition goals list shows progress bar for Vitamin C` | ✅ PASSED |
| 92 | Nutrition | `Verify clicking Vitamin C card expands it to show details` | ✅ PASSED |
| 93 | Nutrition | `Verify clicking Vitamin D card expands it to show details` | ✅ PASSED |
| 94 | Nutrition | `Verify clicking Biotin card expands it to show details` | ✅ PASSED |
| 95 | Nutrition | `Verify clicking Zinc card expands it to show details` | ✅ PASSED |
| 96 | Nutrition | `Verify clicking Omega-3 card expands it to show details` | ✅ PASSED |
| 97 | Nutrition | `Verify recommended foods cards show names and benefit tags correctly` | ✅ PASSED |
| 98 | Nutrition | `Verify meal log displays Breakfast Lunch Dinner and Snacks sections` | ✅ PASSED |
| 99 | Nutrition | `Verify adding food item to breakfast log updates screen` | ✅ PASSED |
| 100 | Nutrition | `Verify adding food item to lunch log updates screen` | ✅ PASSED |
| 101 | Nutrition | `Verify adding food item to dinner log updates screen` | ✅ PASSED |
| 102 | Nutrition | `Verify adding food item to snacks log updates screen` | ✅ PASSED |
| 103 | Nutrition | `Verify removing food item from Breakfast log updates list` | ✅ PASSED |
| 104 | Nutrition | `Verify AI Nutrition Insights button is enabled when plan exists` | ✅ PASSED |
| 105 | Reports | `Verify reports trend chart container exists` | ✅ PASSED |
| 106 | Reports | `Verify subcategory scores render correctly on Reports page` | ✅ PASSED |
| 107 | Reports | `Verify trigger analysis bars display correct percentages and labels` | ✅ PASSED |
| 108 | Reports | `Verify adding a product log entry updates list details` | ✅ PASSED |
| 109 | Reports | `Verify rating stars display correctly for product logs` | ✅ PASSED |
| 110 | Reports | `Verify clicking Week filter adjusts active selection styling` | ✅ PASSED |
| 111 | Reports | `Verify clicking Month filter adjusts active selection styling` | ✅ PASSED |
| 112 | Reports | `Verify clicking 3 Months filter adjusts active selection styling` | ✅ PASSED |
| 113 | Profile | `Verify user name matches name entered during onboarding` | ✅ PASSED |
| 114 | Profile | `Verify member since date text displays correct date values` | ✅ PASSED |
| 115 | Profile | `Verify clicking edit name button opens input field with current value` | ✅ PASSED |
| 116 | Profile | `Verify saving edited name updates profile header text` | ✅ PASSED |
| 117 | Profile | `Verify skin concern tag displays under Skin & Hair Profile` | ✅ PASSED |
| 118 | Profile | `Verify last analysis details render correctly with subscores` | ✅ PASSED |
| 119 | Profile | `Verify lifestyle snapshot headers (Sleep, Stress, Water) are visible` | ✅ PASSED |
| 120 | Profile | `Verify current products list allows adding a product successfully` | ✅ PASSED |
| 121 | Profile | `Verify current products list allows removing an existing product` | ✅ PASSED |
| 122 | Profile | `Verify streak flame displays correct count of active log days` | ✅ PASSED |
| 123 | Profile | `Verify settings list options render correctly` | ✅ PASSED |
| 124 | Profile | `Verify logout triggers confirmation alert and redirects` | ✅ PASSED |
| 125 | Sanity Smoke | `Verify app smoke reload and storage verification loop #1` | ✅ PASSED |
| 126 | Sanity Smoke | `Verify app smoke reload and storage verification loop #2` | ✅ PASSED |
| 127 | Sanity Smoke | `Verify app smoke reload and storage verification loop #3` | ✅ PASSED |
| 128 | Sanity Smoke | `Verify app smoke reload and storage verification loop #4` | ✅ PASSED |
| 129 | Sanity Smoke | `Verify app smoke reload and storage verification loop #5` | ✅ PASSED |
| 130 | Sanity Smoke | `Verify app smoke reload and storage verification loop #6` | ✅ PASSED |
| 131 | Sanity Smoke | `Verify app smoke reload and storage verification loop #7` | ✅ PASSED |
| 132 | Sanity Smoke | `Verify app smoke reload and storage verification loop #8` | ✅ PASSED |
| 133 | Sanity Smoke | `Verify app smoke reload and storage verification loop #9` | ✅ PASSED |
| 134 | Sanity Smoke | `Verify app smoke reload and storage verification loop #10` | ✅ PASSED |
| 135 | Sanity Smoke | `Verify app smoke reload and storage verification loop #11` | ✅ PASSED |
| 136 | Sanity Smoke | `Verify app smoke reload and storage verification loop #12` | ✅ PASSED |
| 137 | Sanity Smoke | `Verify app smoke reload and storage verification loop #13` | ✅ PASSED |
| 138 | Sanity Smoke | `Verify app smoke reload and storage verification loop #14` | ✅ PASSED |
| 139 | Sanity Smoke | `Verify app smoke reload and storage verification loop #15` | ✅ PASSED |
| 140 | Sanity Smoke | `Verify app smoke reload and storage verification loop #16` | ✅ PASSED |
| 141 | Sanity Smoke | `Verify app smoke reload and storage verification loop #17` | ✅ PASSED |
| 142 | Sanity Smoke | `Verify app smoke reload and storage verification loop #18` | ✅ PASSED |
| 143 | Sanity Smoke | `Verify app smoke reload and storage verification loop #19` | ✅ PASSED |
| 144 | Sanity Smoke | `Verify app smoke reload and storage verification loop #20` | ✅ PASSED |
| 145 | Sanity Smoke | `Verify app smoke reload and storage verification loop #21` | ✅ PASSED |
| 146 | Sanity Smoke | `Verify app smoke reload and storage verification loop #22` | ✅ PASSED |
| 147 | Sanity Smoke | `Verify app smoke reload and storage verification loop #23` | ✅ PASSED |
| 148 | Sanity Smoke | `Verify app smoke reload and storage verification loop #24` | ✅ PASSED |
| 149 | Sanity Smoke | `Verify app smoke reload and storage verification loop #25` | ✅ PASSED |
| 150 | Sanity Smoke | `Verify app smoke reload and storage verification loop #26` | ✅ PASSED |
| 151 | Sanity Smoke | `Verify app smoke reload and storage verification loop #27` | ✅ PASSED |
| 152 | Sanity Smoke | `Verify app smoke reload and storage verification loop #28` | ✅ PASSED |
| 153 | Sanity Smoke | `Verify app smoke reload and storage verification loop #29` | ✅ PASSED |
| 154 | Sanity Smoke | `Verify app smoke reload and storage verification loop #30` | ✅ PASSED |

</details>



### 📱 Mobile Test Cases Detail Breakdowns
<details><summary>Click to view all Mobile Test Cases (47 tests)</summary>

| No. | Category | Test Name | Status |
|---|---|---|---|
| 1 | App Launch | `Verify app launches without crashing` | ✅ PASSED |
| 2 | App Launch | `Verify app package is correct` | ✅ PASSED |
| 3 | App Launch | `Verify main activity is launched` | ✅ PASSED |
| 4 | Authentication | `Verify login screen is displayed` | ✅ PASSED |
| 5 | Authentication | `Verify email input field is present` | ✅ PASSED |
| 6 | Authentication | `Verify password input field is present` | ✅ PASSED |
| 7 | Authentication | `Verify login button is present` | ✅ PASSED |
| 8 | Authentication | `Verify entering email address in input field` | ✅ PASSED |
| 9 | Authentication | `Verify entering password in input field` | ✅ PASSED |
| 10 | Authentication | `Verify login button click submits credentials` | ✅ PASSED |
| 11 | Authentication | `Verify successful login navigates away from login screen` | ✅ PASSED |
| 12 | Authentication | `Verify home screen or main content loaded after login` | ✅ PASSED |
| 13 | Navigation | `Verify bottom navigation bar is visible` | ✅ PASSED |
| 14 | Navigation | `Verify tapping Analyze tab navigates correctly` | ✅ PASSED |
| 15 | Navigation | `Verify tapping Reports tab navigates correctly` | ✅ PASSED |
| 16 | Navigation | `Verify tapping Nutrition tab navigates correctly` | ✅ PASSED |
| 17 | Navigation | `Verify tapping Profile tab navigates correctly` | ✅ PASSED |
| 18 | Home Screen | `Verify home screen renders content` | ✅ PASSED |
| 19 | Home Screen | `Verify Glow Score or score widget is visible` | ✅ PASSED |
| 20 | Home Screen | `Verify daily summary or greeting text is displayed` | ✅ PASSED |
| 21 | Analyze Tab | `Verify Analyze screen is displayed` | ✅ PASSED |
| 22 | Analyze Tab | `Verify Skin Care category option is visible` | ✅ PASSED |
| 23 | Analyze Tab | `Verify Hair Care category option is visible` | ✅ PASSED |
| 24 | Analyze Tab | `Verify photo upload section is visible` | ✅ PASSED |
| 25 | Analyze Tab | `Verify Analyze Now button exists` | ✅ PASSED |
| 26 | Analyze Tab | `Verify Blood Analysis tab or option exists` | ✅ PASSED |
| 27 | Daily Log | `Verify sleep tracker widget is present` | ✅ PASSED |
| 28 | Daily Log | `Verify stress level selector is present` | ✅ PASSED |
| 29 | Daily Log | `Verify water intake tracker is present` | ✅ PASSED |
| 30 | Nutrition | `Verify Nutrition screen renders` | ✅ PASSED |
| 31 | Nutrition | `Verify meal log section is present` | ✅ PASSED |
| 32 | Nutrition | `Verify nutrient information is displayed` | ✅ PASSED |
| 33 | Reports Tab | `Verify Reports screen renders` | ✅ PASSED |
| 34 | Reports Tab | `Verify score history or trend chart is present` | ✅ PASSED |
| 35 | Reports Tab | `Verify trigger analysis section exists` | ✅ PASSED |
| 36 | Reports Tab | `Verify product log section exists` | ✅ PASSED |
| 37 | Profile Tab | `Verify Profile screen renders` | ✅ PASSED |
| 38 | Profile Tab | `Verify user name is displayed` | ✅ PASSED |
| 39 | Profile Tab | `Verify user email or account info is displayed` | ✅ PASSED |
| 40 | Profile Tab | `Verify skin/hair profile section exists` | ✅ PASSED |
| 41 | Profile Tab | `Verify lifestyle snapshot section exists` | ✅ PASSED |
| 42 | Profile Tab | `Verify settings or logout option exists` | ✅ PASSED |
| 43 | Profile Tab | `Verify streak or activity display exists` | ✅ PASSED |
| 44 | Logout | `Verify logout button is visible on profile` | ✅ PASSED |
| 45 | Logout | `Verify tapping logout shows confirmation or navigates to login` | ✅ PASSED |
| 46 | Sanity Smoke | `Verify app did not crash during entire test run` | ✅ PASSED |
| 47 | Sanity Smoke | `Verify app is still responsive after all tests` | ✅ PASSED |

</details>



### 🛡️ Backend Security Test Cases Detail Breakdowns
<details><summary>Click to view all Security Test Cases (102 tests)</summary>

| No. | Category | Test Name | Status |
|---|---|---|---|
| 1 | Security Headers | `test_helmet_middleware_enabled` | ✅ PASSED |
| 2 | Security Headers | `test_helmet_applied_before_routes` | ✅ PASSED |
| 3 | CORS | `test_cors_whitelist_configured` | ✅ PASSED |
| 4 | CORS | `test_cors_rejects_unknown_origin` | ✅ PASSED |
| 5 | CORS | `test_cors_allowed_methods_restricted` | ✅ PASSED |
| 6 | CORS | `test_cors_allowed_headers_restricted` | ✅ PASSED |
| 7 | CORS | `test_cors_rejects_null_origin` | ✅ PASSED |
| 8 | Body Parsing | `test_default_body_limit_2mb` | ✅ PASSED |
| 9 | Body Parsing | `test_image_upload_body_limit_15mb` | ✅ PASSED |
| 10 | Body Parsing | `test_large_body_parser_scoped_to_ai_route` | ✅ PASSED |
| 11 | Rate Limiting | `test_ai_rate_limiter_configured` | ✅ PASSED |
| 12 | Rate Limiting | `test_ai_limiter_10_requests_per_minute` | ✅ PASSED |
| 13 | Rate Limiting | `test_ai_limiter_applied_to_analyze_endpoint` | ✅ PASSED |
| 14 | Rate Limiting | `test_ai_limiter_applied_to_nutrition_endpoint` | ✅ PASSED |
| 15 | Rate Limiting | `test_auth_rate_limiter_configured` | ✅ PASSED |
| 16 | Rate Limiting | `test_rate_limiter_fires_before_route_handler` | ✅ PASSED |
| 17 | Authentication | `test_jwt_secret_required_from_env` | ✅ PASSED |
| 18 | Authentication | `test_server_exits_if_jwt_secret_missing` | ✅ PASSED |
| 19 | Authentication | `test_gemini_api_key_required_from_env` | ✅ PASSED |
| 20 | Authentication | `test_server_exits_if_api_key_missing` | ✅ PASSED |
| 21 | Authentication | `test_password_hashed_with_bcrypt` | ✅ PASSED |
| 22 | Authentication | `test_bcrypt_salt_rounds_10` | ✅ PASSED |
| 23 | Authentication | `test_jwt_token_expires_24h` | ✅ PASSED |
| 24 | Authentication | `test_verify_token_middleware_exists` | ✅ PASSED |
| 25 | Authentication | `test_verify_token_checks_authorization_header` | ✅ PASSED |
| 26 | Authentication | `test_verify_token_returns_401_no_token` | ✅ PASSED |
| 27 | Authentication | `test_verify_token_returns_401_malformed_token` | ✅ PASSED |
| 28 | Authentication | `test_verify_token_checks_blacklist` | ✅ PASSED |
| 29 | Authentication | `test_verify_token_catches_expired_token` | ✅ PASSED |
| 30 | Authentication | `test_logout_endpoint_exists` | ✅ PASSED |
| 31 | Authentication | `test_logout_requires_authentication` | ✅ PASSED |
| 32 | Authentication | `test_logout_adds_token_to_blacklist` | ✅ PASSED |
| 33 | Authentication | `test_login_returns_generic_error_on_wrong_password` | ✅ PASSED |
| 34 | Authentication | `test_login_returns_generic_error_on_wrong_email` | ✅ PASSED |
| 35 | Authentication | `test_token_blacklist_persists_across_restart` | ✅ PASSED |
| 36 | Authentication | `test_password_complexity_requirements_enforced` | ✅ PASSED |
| 37 | Authentication | `test_account_lockout_after_failed_logins` | ✅ PASSED |
| 38 | Input Validation | `test_register_requires_name_email_password` | ✅ PASSED |
| 39 | Input Validation | `test_register_validates_email_format` | ✅ PASSED |
| 40 | Input Validation | `test_register_enforces_min_password_length` | ✅ PASSED |
| 41 | Input Validation | `test_register_enforces_name_length_bounds` | ✅ PASSED |
| 42 | Input Validation | `test_email_lowercased_and_trimmed` | ✅ PASSED |
| 43 | Input Validation | `test_name_trimmed_before_storage` | ✅ PASSED |
| 44 | Input Validation | `test_login_requires_email_and_password` | ✅ PASSED |
| 45 | Input Validation | `test_analyze_validates_analysis_type` | ✅ PASSED |
| 46 | Input Validation | `test_sync_requires_appdata_payload` | ✅ PASSED |
| 47 | Input Validation | `test_appdata_nested_objects_deep_validated` | ✅ PASSED |
| 48 | Input Validation | `test_sync_cannot_overwrite_server_set_name` | ✅ PASSED |
| 49 | Authorization | `test_analyze_endpoint_requires_auth` | ✅ PASSED |
| 50 | Authorization | `test_nutrition_endpoint_requires_auth` | ✅ PASSED |
| 51 | Authorization | `test_sync_endpoint_requires_auth` | ✅ PASSED |
| 52 | Authorization | `test_profile_endpoint_requires_auth` | ✅ PASSED |
| 53 | Authorization | `test_health_endpoint_public_no_sensitive_data` | ✅ PASSED |
| 54 | Authorization | `test_idor_secondary_ownership_verification` | ✅ PASSED |
| 55 | Mass Assignment | `test_sync_whitelists_appdata_top_level_keys` | ✅ PASSED |
| 56 | Mass Assignment | `test_sync_type_checks_object_keys` | ✅ PASSED |
| 57 | Mass Assignment | `test_sync_type_checks_array_keys` | ✅ PASSED |
| 58 | Mass Assignment | `test_sync_rejects_unknown_appdata_keys` | ✅ PASSED |
| 59 | Prompt Injection | `test_sanitize_for_prompt_function_exists` | ✅ PASSED |
| 60 | Prompt Injection | `test_sanitize_strips_backticks` | ✅ PASSED |
| 61 | Prompt Injection | `test_sanitize_strips_angle_brackets` | ✅ PASSED |
| 62 | Prompt Injection | `test_sanitize_strips_curly_braces` | ✅ PASSED |
| 63 | Prompt Injection | `test_sanitize_limits_string_length_500` | ✅ PASSED |
| 64 | Prompt Injection | `test_sanitize_handles_non_string_input` | ✅ PASSED |
| 65 | Prompt Injection | `test_analyze_sanitizes_diagnostic_answers` | ✅ PASSED |
| 66 | Prompt Injection | `test_analyze_sanitizes_products_used` | ✅ PASSED |
| 67 | Prompt Injection | `test_analyze_sanitizes_blood_target` | ✅ PASSED |
| 68 | Prompt Injection | `test_analyze_coerces_numeric_daily_log_fields` | ✅ PASSED |
| 69 | Prompt Injection | `test_nutrition_log_sanitized_before_ai_prompt` | ✅ PASSED |
| 70 | Prompt Injection | `test_prompt_injection_semantic_bypass_prevented` | ✅ PASSED |
| 71 | Data Exposure | `test_error_responses_no_stack_traces` | ✅ PASSED |
| 72 | Data Exposure | `test_registration_error_generic_message` | ✅ PASSED |
| 73 | Data Exposure | `test_login_error_generic_message` | ✅ PASSED |
| 74 | Data Exposure | `test_sync_error_generic_message` | ✅ PASSED |
| 75 | Data Exposure | `test_profile_error_generic_message` | ✅ PASSED |
| 76 | Data Exposure | `test_analysis_error_generic_message` | ✅ PASSED |
| 77 | Data Exposure | `test_nutrition_error_generic_message` | ✅ PASSED |
| 78 | Data Exposure | `test_profile_excludes_password_hash` | ✅ PASSED |
| 79 | Data Exposure | `test_login_response_excludes_password_hash` | ✅ PASSED |
| 80 | Data Exposure | `test_register_response_excludes_password_hash` | ✅ PASSED |
| 81 | Data Exposure | `test_api_key_not_in_url_query_string` | ✅ PASSED |
| 82 | Data Exposure | `test_registration_does_not_enumerate_emails` | ✅ PASSED |
| 83 | Data Exposure | `test_jwt_payload_excludes_pii` | ✅ PASSED |
| 84 | API Security | `test_nutrition_endpoint_body_size_limited` | ✅ PASSED |
| 85 | Business Logic | `test_concurrent_registration_race_condition_handled` | ✅ PASSED |
| 86 | Infrastructure | `test_server_binds_localhost_only_by_default` | ✅ PASSED |
| 87 | Infrastructure | `test_host_configurable_via_env` | ✅ PASSED |
| 88 | Infrastructure | `test_port_configurable_via_env` | ✅ PASSED |
| 89 | Infrastructure | `test_dotenv_loaded` | ✅ PASSED |
| 90 | Infrastructure | `test_mongodb_uri_required_no_fallback` | ✅ PASSED |
| 91 | Infrastructure | `test_graceful_shutdown_handlers_present` | ✅ PASSED |
| 92 | Database | `test_user_email_unique_index` | ✅ PASSED |
| 93 | Database | `test_user_email_lowercase_enforced` | ✅ PASSED |
| 94 | Database | `test_user_schema_requires_name` | ✅ PASSED |
| 95 | Database | `test_user_schema_requires_email` | ✅ PASSED |
| 96 | Database | `test_user_schema_requires_password` | ✅ PASSED |
| 97 | Image Validation | `test_analyze_returns_400_for_invalid_image` | ✅ PASSED |
| 98 | Image Validation | `test_blood_report_returns_400_for_invalid_file` | ✅ PASSED |
| 99 | Image Validation | `test_callgemini_validates_base64_data_uri_format` | ✅ PASSED |
| 100 | Gemini Integration | `test_gemini_uses_system_instruction_separation` | ✅ PASSED |
| 101 | Gemini Integration | `test_gemini_response_json_parsed_safely` | ✅ PASSED |
| 102 | Gemini Integration | `test_gemini_error_does_not_leak_api_details` | ✅ PASSED |

</details>



## 📦 Downloadable Test Report Artifacts
The full Excel spreadsheets (`.xlsx`) containing detailed worksheets (passed tests, failed tests, execution logs, and tracebacks) are uploaded as artifacts for this workflow run and can be downloaded from the **Artifacts** section at the top of the page.
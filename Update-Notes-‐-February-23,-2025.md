# Home Screen Enhancements
- Automatic Refresh on Navigation:
  - Ensured that the HomeScreen is refreshed automatically when navigating back from the PostProductScreen.
  - Used await Navigator.push to wait for the result of the navigation and called fetchProducts to refresh the data.

# Product Upload Enhancements
- Optimized Image Upload:
  - Used Future.wait to upload images concurrently, reducing the overall upload time.
  - Added a loading indicator while the images are being uploaded and disabled the submit button during the upload process.
- Image Validation:
  - Added validation to ensure that at least one image is attached before submitting the product.
- Set Writer Field:
  - Set the writer field to the logged-in user's ID when uploading a product.
- Set Creation Timestamp:
  - Set the `cret_wk_dtm` field to the server timestamp using FieldValue.serverTimestamp().

# Firebase Configuration
- Firebase Storage Rules:
  - Updated Firebase Storage rules to allow read and write access for authenticated users.
Ensured that Firebase configuration files (google-services.json for Android and GoogleService-Info.plist for iOS) are ignored by Git.
  - Error Handling for Image Loading

# Code Refactoring
- Refactored HomeScreen and PostProductScreen:
  - Improved code readability and maintainability by refactoring the HomeScreen and PostProductScreen components.
  - Ensured that the fetchProducts method is called every time the HomeScreen is entered.
Updated the Product DTO and the product upload logic to include new fields: 
    - imageUrls
    - prices
    - description
    - name
    - writer
    - status
    - cret_wk_dtm
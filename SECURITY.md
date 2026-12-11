# Security configuration

## Firebase

The Firebase web API key is not a secret and must remain in browser code. It is protected by Firebase API restrictions and Firestore rules, not by hiding it.

1. In Google Cloud Console, restrict the browser key to the production website origins:
   - `https://joahwandersloot.github.io/*`
   - optionally `http://localhost:*` for local development
2. Enable only the APIs used by the app: Firebase Authentication and Cloud Firestore.
3. Rotate the existing key because it is already present in Git history.
4. In Firebase Authentication, enable only GitHub and add both production domains to the authorized domains:
   - `joahwandersloot.github.io`
   - `glory-ranking-json.firebaseapp.com`
5. In the GitHub OAuth app, configure the callback URL exactly as:
   `https://glory-ranking-json.firebaseapp.com/__/auth/handler`
   Also verify that the Client Secret in Firebase is the secret belonging to this OAuth app.
6. Create `admins/<Firebase Auth UID>` in Firestore. The document can be empty; the document's existence grants admin access.
7. Deploy the rules and hosting:

   ```sh
   firebase deploy --only firestore:rules,hosting
   ```

   The included GitHub Actions workflow deploys every push to `main`. Add a GitHub repository secret named `FIREBASE_SERVICE_ACCOUNT_GLORY_RANKING_JSON` containing a Firebase service account with Firebase Hosting and Firestore rules deployment permissions.

Never add a Firebase Admin SDK private key or service-account JSON to this repository.

## Hosting headers

GitHub Pages does not allow custom response headers such as `X-Frame-Options`, `X-Content-Type-Options`, or `Permissions-Policy`. The CSP and referrer policy in `index.html` are applied where supported.

The included Firebase Hosting configuration adds all response headers and can be deployed with the command above or the GitHub Actions workflow. After deployment, configure the Firebase Hosting domain as the production domain and update the API key restrictions accordingly.

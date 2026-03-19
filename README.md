# Project Review: Mesto React (Sprint 14)

Hi there! 👋 I've reviewed your Mesto project and wanted to share some feedback. You've built a solid foundation for this React app—the routing, context, and component structure are all in place. Below you'll find notes that highlight what's working well and a few suggestions to make the app even stronger.

---

## Project Structure Checklist

| Requirement | Status | Notes |
|-------------|--------|-------|
| HTML, CSS, JS in src folder | ✅ | Correct structure |
| CRA infrastructural files | ✅ | Uses react-scripts |
| index.css and index.js | ✅ | Present in src |
| index.html in public | ✅ | Present |
| blocks directory | ✅ | Present in src/blocks |
| images folder | ✅ | Present in src/images |
| Required components | ⚠️ | api.js in components (should be utils); ProtectedRoute in auth (acceptable) |
| utils directory with api.js | ⚠️ | api.js is in components/ |
| contexts/CurrentUserContext.js | ✅ | Present |
| README.md | ✅ | Present |
| .gitignore (node_modules, dist) | ⚠️ | Consider adding at project root |

---

## Detailed Code Review

### Item #1: Hook Order & State Declaration
**File:** `src/components/App.js` (Lines 40-58)  
**Priority:** 🔴 Critical

**Tutor's Feedback:** "Hi there! I noticed that your `useEffect` hooks reference `setEmail` and `setIsLoggedIn` before those state variables are declared. In React, hooks must be called in the same order on every render—and you can't use a state setter before its corresponding `useState` has run. That's why we declare all state at the top of the component first. It keeps everything predictable and helps React sync your UI correctly."

**Suggested Fix:** "Move all `useState` declarations to the top of the component, before any `useEffect` hooks. That way, your effects will always have access to the setters they need."

---

### Item #2: Duplicate API Calls on Mount
**File:** `src/components/App.js` (Lines 27-34 and 71-76)  
**Priority:** 🔴 Critical

**Tutor's Feedback:** "You've got a nice setup with `getAppInfo()` fetching both cards and user data. One thing I noticed: you're also calling `getUserInfo()` in a separate effect. That means user data is fetched twice on mount. The brief asks for a single API request for user and cards on mount. By removing the second `useEffect`, you'll avoid unnecessary requests and keep your data flow cleaner."

**Suggested Fix:** "Remove the second `useEffect` that calls `getUserInfo()`. The first effect already handles everything via `getAppInfo()`, which internally calls both `getCardList()` and `getUserInfo()`."

---

### Item #3: API Calls Without Authentication Check
**File:** `src/components/App.js` (Lines 27-34)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You've got a good token check in place. One idea: consider calling `getAppInfo()` only after the token check confirms the user is authenticated. That way, you avoid fetching data when the user isn't logged in, and it keeps the flow: check token → if valid, fetch data → show main content."

**Suggested Fix:** "Combine the token check and data fetching so that `getAppInfo()` runs only when the token is valid."

---

### Item #4: ProtectedRoute Missing Path
**File:** `src/auth/ProtectedRoute.js` (Lines 5-9)  
**Priority:** 🔴 Critical

**Tutor's Feedback:** "Nice work on the ProtectedRoute component—it protects the main route correctly. One small thing: in React Router, a `<Route>` without a `path` prop matches every route. When it's first in a `<Switch>`, it can intercept every navigation, so users trying to reach /signup might get redirected before that route can render. Adding the path makes the routing match exactly what you intend."

**Suggested Fix:** "Pass the path to the Route: `<Route exact path={props.path || "/"}>.` Also use `to="/signin"` (absolute path) instead of `to="./signin"` (relative) so the redirect works reliably."

---

### Item #5: onSignOut Does Not Clear JWT
**File:** `src/components/Header.js` (Lines 8-14)  
**Priority:** 🔴 Critical

**Tutor's Feedback:** "Your sign-out logic updates the UI state nicely. The brief also asks for the JWT to be removed from localStorage when the user signs out. Right now, if someone signs out and then refreshes, the token check might still see the old token and treat them as logged in. Clearing the token keeps the app state consistent and more secure."

**Suggested Fix:** "Add `localStorage.removeItem('jwt');` inside `onSignOut` before redirecting."

---

### Item #6: Wrong Redirect After Sign Out
**File:** `src/components/Header.js` (Line 14)  
**Priority:** 🔴 Critical

**Tutor's Feedback:** "Your redirect after sign out is almost there. The brief specifies that after sign out, the user should be sent to the sign-in page. A small tweak: redirect to `/signin` instead of `/signup` so it matches the requirements."

**Suggested Fix:** "Change `history.push('/signup')` to `history.push('/signin')`."

---

### Item #7: Header Does Not Display User Email
**File:** `src/components/Header.js` (Line 21)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You're already passing the user's email from App to the Header—that's great. The last step is to display it in the header. Right now the `header__user` element is empty. Adding the email there will give users a clear confirmation that they're logged in."

**Suggested Fix:** "Update the Header to accept the `email` prop and render it: `<p className="header__user">{email}</p>`."

---

### Item #8: auth.js JWT Property Inconsistency
**File:** `src/auth/auth.js` (Lines 33-36)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "Your auth flow is set up well. One thing to double-check: some APIs return `data.token` while others return `data.jwt`. In Login.js you're checking `res.token`, so the API might return the token under that key. Make sure the property you use in `auth.js` matches what the API actually returns—that way the token is stored correctly every time."

**Suggested Fix:** "Verify the API response structure. If it returns `token`, use `data.token`. If it returns `jwt`, use `data.jwt`. Keep it consistent across auth.js and Login.js."

---

### Item #9: checkToken API Response Handling
**File:** `src/auth/auth.js` (Lines 47-54)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You've got a good token validation flow. When the token is invalid (status !== 200), the function doesn't return anything, so the promise resolves to `undefined`. In App, you then try to access `res.data.email`, which would throw if `res` is undefined. Adding explicit handling for non-200 responses makes the flow more robust."

**Suggested Fix:** "Return `null` when the status is not 200, e.g. `if (response.status === 200) { return response.json(); } return null;`"

---

### Item #10: API Location (Project Structure)
**File:** `src/components/api.js`  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "Your API class is well structured and easy to follow. The brief suggests keeping api.js in a utils directory. Moving it there would help separate concerns: components handle UI, utils handle API logic. It's a small organizational change that makes the project easier to navigate."

**Suggested Fix:** "Create `src/utils/api.js`, move the file, and update imports in App.js, EditAvatarPopup.js, etc."

---

### Item #11: EditAvatarPopup Contains API Logic
**File:** `src/components/EditAvatarPopup.js` (Lines 17-22)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You've done a great job keeping API logic in App for EditProfile and AddPlace popups. The avatar update follows a similar pattern—it would fit nicely if the API call lived in App and was passed down as a prop (e.g. `onUpdateAvatar`). That keeps all API logic in one place and makes the popup a presentational component."

**Suggested Fix:** "Move the `api.setUserAvatar` call to App.js, create `handleUpdateAvatar` there, and pass it to EditAvatarPopup as `onUpdateAvatar`."

---

### Item #12: AddPlacePopup Missing onClose
**File:** `src/components/AddPlacePopup.js` (Lines 26-28)  
**Priority:** 🔴 Critical

**Tutor's Feedback:** "Your AddPlace popup is wired up nicely. One small thing: the close button in the popup needs the `onClose` prop to work. App already passes `onClose`—you just need to forward it to PopupWithForm. That way, users can dismiss the popup when they click the X."

**Suggested Fix:** "Add `onClose={onClose}` to the PopupWithForm component and ensure AddPlacePopup receives `onClose` in its props."

---

### Item #13: Remove Card Popup Not Wired
**File:** `src/components/App.js` (Line 178)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You've got a confirmation popup for the remove-card action. If you want to use it, it needs to be wired: add state for the card to delete, pass `onClose` and `onSubmit` (which calls `handleCardDelete`), and trigger the popup from the Card's delete button. If you prefer to delete immediately without confirmation, you can remove this popup and keep the current delete flow."

---

### Item #14: Missing login.css File
**File:** `src/components/Login.js` (Line 3)  
**Priority:** 🔴 Critical

**Tutor's Feedback:** "Your Login form looks good. The import path `../blocks/login/login.css` points to a file that doesn't exist—the project uses the auth-form styles instead. That import would cause a build error. Switching to the auth-form styles (or removing the import if they're already global) will fix it."

**Suggested Fix:** "Change the import to `import '../blocks/auth-form/auth-form.css'` or remove it if auth-form is already imported in index.css."

---

### Item #15: Naming Conventions (camelCase)
**File:** `src/components/Register.js` (Lines 5-6, 23, 28)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "Your Register form is well structured. The brief asks for camelCase for function and variable names. Using `setEmail` and `setPassword` (instead of `setemail` and `setpassword`) keeps the code consistent with the rest of the project and follows common JavaScript conventions."

**Suggested Fix:** "Rename to `setEmail` and `setPassword`, and update all references."

---

### Item #16: Naming Conventions (Login.js)
**File:** `src/components/Login.js` (Line 9, 38)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "Same idea as Register—using `setPassword` for the setter keeps the naming consistent with camelCase."

**Suggested Fix:** "Rename to `setPassword`."

---

### Item #17: Function Naming Conventions
**File:** `src/components/EditProfilePopup.js` (Lines 9-14)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "Your form handlers are clear and do the right thing. The brief suggests function names that start with a verb and use camelCase. Names like `handleNameChange` and `handleDescriptionChange` would match the rest of your codebase and make the code easier to scan."

---

### Item #18: EditProfilePopup Initial State
**File:** `src/components/EditProfilePopup.js` (Lines 6-7)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You're correctly populating the form from `currentUser` in the effect. For the initial state, using `useState('')` for string inputs avoids the 'controlled to uncontrolled' warning and keeps the form inputs predictable from the start."

**Suggested Fix:** "Use `useState('')` for string inputs instead of `useState()`."

---

### Item #19: EditAvatarPopup Error Handling
**File:** `src/components/EditAvatarPopup.js` (Lines 17-22)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You've got the avatar update logic in place. Adding a `.catch()` to the API promise helps when the request fails—you can log the error or show a message to the user. It's also a good idea to remove any `console.log` before production."

**Suggested Fix:** "Add `.catch((err) => console.log(err))` and remove the `console.log`."

---

### Item #20: AddPlacePopup setname
**File:** `src/components/AddPlacePopup.js` (Lines 5, 9)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "Using `setName` instead of `setname` keeps the naming consistent with camelCase."

---

### Item #21: Login Error Handling
**File:** `src/components/Login.js` (Lines 16-22)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "Your login flow is set up well. One thing that would improve the experience: if the login request fails, the user doesn't get any feedback. Adding a `.catch()` to the API call lets you handle errors—for example, showing a message or setting an error state."

**Suggested Fix:** "Add `.catch((err) => { console.log(err); /* optionally set error state for UI */ })`."

---

### Item #22: Register onRegister Response Structure
**File:** `src/components/App.js` (Lines 134-143)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You're checking `res.data._id` for success. Some APIs return the user object directly (e.g. `{ _id: "..." }`) instead of wrapping it in `data`. It's worth confirming the API response shape so the success check matches the actual structure."

**Suggested Fix:** "If the API returns `{ _id: "..." }`, use `res._id` instead of `res.data._id`."

---

### Item #23: Main Component currentUser Safety
**File:** `src/components/Main.js` (Lines 8-16)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "Main is correctly subscribed to the context. There can be a brief moment before redirect when `currentUser` is still loading. Adding a guard like `if (!currentUser) return null;` or a loading state prevents any crashes during that initial load."

---

### Item #24: Card Component currentUser Safety
**File:** `src/components/Card.js` (Lines 21-24)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You're using the context well. Optional chaining (`currentUser?._id`) can help when `currentUser` might be false or undefined during the initial render."

**Suggested Fix:** "Use `currentUser?._id` where appropriate."

---

### Item #25: ImagePopup Alt Text
**File:** `src/components/ImagePopup.js` (Line 8)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You've got the image popup working nicely. Adding a descriptive `alt` attribute (e.g. `alt={card ? card.name : 'Card image'}`) helps screen readers and improves accessibility."

---

### Item #26: InfoTooltip Status for Error
**File:** `src/components/App.js` (Lines 134-143)  
**Priority:** 🟡 Improvement

**Tutor's Feedback:** "You're showing the success tooltip on registration—that's great. Adding a similar flow for the error case (e.g. `setTooltipStatus('error'); setIsInfoToolTipOpen(true);` in the `.catch` block) gives users clear feedback when registration fails."

---

## Well Done (Praise)

### Item #27: CurrentUserContext Structure
**File:** `src/contexts/CurrentUserContext.js`  
**Priority:** 🟢 Praise

**Tutor's Feedback:** "This is a clean and minimal implementation. You've correctly created and exported the context from a separate file in the contexts directory, exactly as required. Well done!"

---

### Item #28: Main and Card Subscribe to Context
**File:** `src/components/Main.js`, `src/components/Card.js`  
**Priority:** 🟢 Praise

**Tutor's Feedback:** "Both Main and Card correctly use `React.useContext(CurrentUserContext)` to access the current user. The context subscription is implemented as specified. Great job!"

---

### Item #29: State Lifted to App
**File:** `src/components/App.js`  
**Priority:** 🟢 Praise

**Tutor's Feedback:** "This is a fantastic example of lifting state correctly. Cards, currentUser, and popup states are all in the right place, and Main receives data and callbacks as props. This follows the required architecture. Keep up this level of modularity!"

---

### Item #30: Popup Submit Handlers
**File:** `src/components/EditProfilePopup.js`, `src/components/AddPlacePopup.js`  
**Priority:** 🟢 Praise

**Tutor's Feedback:** "EditProfilePopup and AddPlacePopup contain only the submit event handlers and call the parent's handlers (onUpdateUser, onAddPlace). The API logic stays in App. This matches the requirements. Well done!"

---

### Item #31: BEM and Project Structure
**File:** `src/blocks/`, `src/index.css`  
**Priority:** 🟢 Praise

**Tutor's Feedback:** "The blocks directory uses nested BEM structure consistently, and stylesheets are properly connected via index.css. The organization is clear and maintainable. Great work!"

---

### Item #32: useHistory Usage
**File:** `src/components/Login.js`, `src/components/Header.js`  
**Priority:** 🟢 Praise

**Tutor's Feedback:** "The `useHistory()` hook is used correctly for programmatic navigation after login and sign out. Good implementation!"

---

### Item #33: Route Structure
**File:** `src/components/App.js`  
**Priority:** 🟢 Praise

**Feedback:** "Switch, Route, and Redirect are used. The / route is protected, and /signup and /signin are not wrapped in ProtectedRoute. The routing structure aligns with the requirements."

---

## General Summary

### What Was Done Well
- **Context & State Management:** CurrentUserContext is set up correctly, and Main/Card are properly subscribed. State is lifted to App as required.
- **Component Architecture:** Popup components (EditProfile, AddPlace) correctly delegate API logic to App. The separation of concerns is mostly correct.
- **Routing:** Switch, Route, Redirect, and ProtectedRoute are used. useHistory is applied correctly for navigation.
- **Styling:** BEM structure and CSS organization are solid. Blocks and auth-form styles are well structured.
- **Core Features:** Card like/delete, profile edit, avatar edit, and add place flows are implemented with the right structure.

### Key Points to Focus On
These items will help bring the project fully in line with the requirements:
1. **Hook order:** Move all useState declarations above any useEffect that uses them (App.js).
2. **Duplicate API calls:** Remove the redundant getUserInfo useEffect; rely on getAppInfo.
3. **ProtectedRoute:** Add the `path` prop to the inner Route and fix Redirect to `/signin`.
4. **Sign out:** Clear JWT from localStorage and redirect to `/signin` (not `/signup`).
5. **AddPlacePopup:** Pass `onClose` to PopupWithForm so the close button works.
6. **Missing file:** Fix or remove the login.css import in Login.js.
7. **Header:** Clear JWT on sign out and display the user email when logged in.

### Ideas for Further Improvement
- **API location:** Moving api.js to `src/utils/` would improve project structure.
- **Naming:** Using consistent camelCase (setEmail, setPassword, handleNameChange) keeps the codebase tidy.
- **Error handling:** Adding .catch() to API calls and handling registration/login errors in the UI gives users clearer feedback.
- **Guards:** Adding null checks for currentUser in Main and Card helps avoid crashes during loading.
- **EditAvatarPopup:** Moving the API call to App.js keeps all API logic in one place.
- **.gitignore:** Adding a root .gitignore that includes node_modules and build/dist is a good practice.

---

Overall, you've built a solid foundation for this React app. The routing, context, and component structure are in place, and the core features work. Addressing the critical items (hook order, ProtectedRoute path, JWT cleanup, and AddPlacePopup onClose) will bring it in line with the requirements and make it more robust. Keep up the good work—you're on the right track!

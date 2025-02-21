
## 1. Java Coding Standards

### 1.1 General Conventions
- Use **CamelCase** (with the first letter capitalized) for class names (e.g., `UserProfile`).
- Use **camelCase** (with the first letter in lowercase)for variables and method names (e.g., `userList`, `fetchUserData()`).
- Use **UPPER_CASE_SNAKE_CASE** for constants (e.g., `MAX_RETRY_COUNT`).
- Keep lines **under 100 characters** whenever possible.
- **Avoid magic numbers**; use constants instead.
- Use `final` for variables that should not change.

### 1.2 Naming Conventions
- **Class Names**: Nouns in `PascalCase` (e.g., `OrderManager`).
- **Method Names**: Verbs in `camelCase` (e.g., `calculateTotalPrice()`).
- **Variable Names**: Descriptive, in `camelCase` (e.g., `userEmail`).
- **Boolean Variables**: Should sound like yes/no questions (e.g., `isUserLoggedIn`).
- **Interfaces**: Name should end with `able` or start with `I` (e.g., `Serializable`, `IUserDao`).
- **Constants**: Use `UPPER_CASE_SNAKE_CASE` (e.g., `MAX_LOGIN_ATTEMPTS`).
- **Enums**: Use `PascalCase` for names and constants (e.g., `UserType.ADMIN`).

### 1.3 Java File Structure
```java
// 1. Package Declaration
package com.example.app;

// 2. Imports (Alphabetically Sorted)
import java.util.List;
import java.util.Map;

// 3. Class Definition (Javadoc style)
/**
 * Fetches the user by their unique ID.
 *
 * @param userId The unique identifier of the user.
 * @return The user object if found, otherwise null.
 * @throws IllegalArgumentException If the userId is null.
 */
public class User {
    // 4. Constants
    private static final int MAX_LOGIN_ATTEMPTS = 5;

    // 5. Instance Variables
    private String username;
    private String email;

    // 6. Constructors
    public User(String username, String email) {
        this.username = username;
        this.email = email;
    }

    // 7. Getters & Setters
    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    // 8. Business Logic Methods
    public void resetPassword() {
        System.out.println("Password reset link sent to " + email);
    }
}
```

## 2. Javadoc Standards

### 2.1 General Rules
- Every **public class**, **method**, and **field** must have Javadoc comments.
- Use `@param`, `@return`, and `@throws` where necessary.
- Describe methods clearly, including side effects.
- Keep comments **concise but descriptive**.

### 2.2 Javadoc Example
```java
/**
 * Fetches the user by their unique ID.
 *
 * @param userId The unique identifier of the user.
 * @return The user object if found, otherwise null.
 * @throws IllegalArgumentException If the userId is null.
 */
public User getUserById(String userId) {
    if (userId == null) {
        throw new IllegalArgumentException("User ID cannot be null");
    }
    return userRepository.findUserById(userId);
}
```

## 3. Git Commit & Branching Rules

### 3.1 Commit Message Guidelines
Follow this format:
```
[type]: [Short Summary]

[Optional Detailed Explanation]

[Issue Reference]
```
Example:
```
feat: Implement user authentication

- Added JWT-based authentication
- Implemented login/logout functionality

Closes #12
```

### 3.2 Commit Types
| Type      | Description |
|-----------|------------|
| feat      | A new feature |
| fix       | A bug fix |
| docs      | Documentation changes |
| style     | Code formatting, no logic changes |
| refactor  | Code refactoring without changing functionality |
| perf      | Performance improvements |
| test      | Adding or modifying tests |
| chore     | Minor changes, dependencies, scripts |

### 3.3 Branching Strategy
#### Main Branches
- `main` - Production-ready code only.
- `develop` - Integration branch for features before merging into `main`.

#### Feature Branches
- **Feature branches:** `feature/[feature-name]`
- Please pull and push so we don't have duplicates.

Example:
```
git checkout -b feature/user-login
```

### 3.4 Pull Request Guidelines
- Always **create a new branch** for each feature.
- **Do not commit directly to `main` or `develop`**.
- Before committing a PR: write tests. **Ensure all tests pass** before submitting a PR.
- Get at least **one peer review** before merging.

## 4. Code Review Process
- Check for **code readability, efficiency, and maintainability**.
- Ensure **proper error handling and logging**.
- Verify **no hardcoded values** and proper use of constants.

---

### Step-by-Step: Merging a Feature Branch into `develop` then `main`

Once you've completed your task on a feature branch, follow these steps to properly merge it into `main` while keeping all branches intact.  

#### **1. Ensure You Are Up to Date**  
Before merging, make sure your branch has the latest changes from `develop`:  
```sh
git checkout develop
git pull origin develop
```
Then, switch back to your feature branch:  
```sh
git checkout feature/[feature-name]
git merge develop
```
Resolve any conflicts if they arise.

#### **2. Commit and Push Your Final Changes**  
Make sure your commits are linked to the relevant issue(s) (issue tracking). Use:  
```sh
git commit -m "feat: Implemented feature X, resolves #123"
git push origin feature/[feature-name]
```

#### **3. Open a Pull Request (PR) to `develop`**  
- Go to your repository on GitHub.  
- Open a PR from `feature/[feature-name]` → `develop`.  
- Request at least **one peer review**.  
- Address any requested changes.  

#### **4. Merge into `develop`**  
Once approved, merge your PR into `develop` using **squash and merge** (if required).  
```sh
git checkout develop
git pull origin develop
git merge --no-ff feature/[feature-name]
git push origin develop
```

#### **5. Open a Pull Request (PR) to `main`**  
After integration testing is complete in `develop`, create a new PR from `develop` → `main`.  
- Ensure **all tests pass**.  
- Get **final approval** before merging.  

#### **6. Merge `develop` into `main`**  
```sh
git checkout main
git pull origin main
git merge --no-ff develop
git push origin main
```

#### **7. Keep Feature Branch (for Future Work)**  
 **do not delete the branch**.  
- Otherwise, consider archiving it by renaming it (e.g., `archive/feature-name`).  

---
5. XML Naming Conventions
<p>To maintain <strong>consistency and readability</strong>, all XML resource IDs should follow a structured naming pattern.</p>
<h4><strong>5.1 General Rules</strong></h4>
<ul>
<li><strong>Use lowercase with underscores (<code inline="">snake_case</code>)</strong> for XML IDs.</li>
<li><strong>Prefix each ID with a descriptive abbreviation</strong> based on the component type.</li>
<li><strong>Use meaningful names</strong> that describe the purpose of the element.</li>
</ul>
<h4><strong>5.2 Prefix Naming Standards</strong></h4>

Component Type | Prefix Example | Description
-- | -- | --
Button | btn_ | btn_submit, btn_login
TextView | tv_ | tv_username, tv_welcome_message
EditText | et_ | et_password, et_search_query
ImageView | iv_ | iv_profile_pic, iv_home_icon
RecyclerView | rv_ | rv_mood_list, rv_notifications
CardView | cv_ | cv_mood_event, cv_user_profile
LinearLayout | ll_ | ll_buttons_group, ll_profile_container
ConstraintLayout | cl_ | cl_main_container, cl_toolbar
RelativeLayout | rl_ | rl_user_info_section, rl_popup_window
FrameLayout | fl_ | fl_fragment_container, fl_bottom_sheet
ScrollView | sv_ | sv_settings, sv_terms_conditions
Switch | switch_ | switch_dark_mode, switch_notifications
CheckBox | cb_ | cb_terms_accepted, cb_enable_sync
RadioButton | rb_ | rb_male, rb_female
ProgressBar | pb_ | pb_loading, pb_download_progress


<h4><strong>5.3 Example Usage in XML</strong></h4>
<pre><code class="language-xml">&lt;Button
    android:id="@+id/btn_submit"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Submit"/&gt;

&lt;TextView
    android:id="@+id/tv_welcome_message"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Welcome to the app!"/&gt;

</code>


--- 
Summary:
✅ Java Coding Standards Checklist
1. General Conventions
✔️ Use PascalCase for class names (e.g., UserProfile).
✔️ Use camelCase for variables and method names (e.g., userList, fetchUserData()).
✔️ Use UPPER_CASE_SNAKE_CASE for constants (e.g., MAX_RETRY_COUNT).
✔️ Keep lines under 100 characters whenever possible.
✔️ Avoid magic numbers; use constants instead.
✔️ Use final for variables that should not change.

2. Naming Conventions
✔️ Class names are nouns (e.g., OrderManager).
✔️ Method names are verbs (e.g., calculateTotalPrice()).
✔️ Boolean variables are questions (e.g., isUserLoggedIn).
✔️ Interface names end with able or start with I (e.g., Serializable, IUserDao).
✔️ Enum names and constants follow PascalCase (e.g., UserType.ADMIN).

3. Java File Structure
✔️ Package declaration at the top.
✔️ Javadoc comments for every public class, method, and field.
✔️ Class members follow a structured order

4. Javadoc Documentation
✔️ Every public class, method, and field has Javadoc comments.
✔️ Use @param, @return, and @throws where necessary.
✔️ Comments are concise and meaningful.

5. Git Commit & Branching
✔️ Follow the commit message format: [type]: [Short Summary].
✔️ Use feature branches: feature/[feature-name].
✔️ Never commit directly to main or develop. Merge develop into your branch first, resolve all conflicts there, and then make a PR into develop.
✔️ Get at least one peer review before merging.
✔️ Ensure all tests pass before submitting a pull request.

6. Code Review Process
✔️ Code is readable, efficient, and maintainable.
✔️ No hardcoded values (use constants).
✔️ Proper error handling and logging is in place.

7. XML Naming Conventions
✔️ Use snake_case for XML resource IDs (e.g., btn_submit, tv_welcome_message).
✔️ Use proper prefixes based on component type (e.g., btn_, tv_, et_).
✔️ Layouts follow a structured hierarchy for readability.


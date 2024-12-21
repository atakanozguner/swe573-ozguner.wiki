# User Tests (Condensed)

| **Test Case** | **Objective**            | **Steps**                           | **Outcome**                     | **Result**      | **Notes**                                  |
|---------------|--------------------------|-------------------------------------|----------------------------------|-----------------|-------------------------------------------|
| **1**         | Verify user registration | Enter details & click "Register."   | Redirected to login page.        | ⚠️ Partial      | "Success" message displayed on local tests, doesn't show up on AWS Deployment.                        |
| **2**         | Test login functionality | Enter credentials & click "Login."  | Redirected to "Posts" page.      | ⚠️ Partial      | Worked flawlessly on local, had to click several times on AWS Deployment.                        |
| **3**         | View posts               | Navigate to "Posts" page.           | Posts displayed.                 | ✅ Success      | No issues.                                |
| **4**         | Search posts             | Enter keyword & click "Search."     | Relevant posts displayed.        | ✅ Success      | No issues. |
| **5**         | Verify "Hot Posts" page  | Navigate to "Hot Posts" page.       | Sorted by popularity.            | ✅ Success      | Sorting worked as expected.              |
| **6**         | Create a post            | Fill form & click "Create Post."    | Post added to "Posts" page.      | ✅ Success      | No issues.      |
| **7**         | Comment on posts         | Enter & submit a comment.           | Comment appears below post.      | ✅ Success      | Works seamlessly.                        |
| **8**         | Test comment voting      | Click "Upvote" or "Downvote."       | Score updates.                   | ✅ Success      | No issues.        |
| **9**         | Verify logout            | Click "Logout."                     | Redirected to home page.         | ✅ Success      | Works as expected.                       |


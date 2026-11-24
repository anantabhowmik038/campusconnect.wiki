<html>
<body>
<!--StartFragment--><h1><span>Coding Standards and Guidelines</span></h1><p><strong><span>Project:</span></strong><span> CampusConnect — Campus Event &amp; Club Management System</span><br><strong><span>Course:</span></strong><span> CSE451 — Software Engineering</span><br><strong><span>Responsible Member:</span></strong><span> Tasnim Binte Rabbani</span><br><strong><span>Status:</span></strong><span> Adopted and Actively Followed Across F01–F12 Implementation</span></p><div><hr></div><h2><span>1. Purpose</span></h2><p><span>Coding standards provide our team with a shared set of guidelines for writing, formatting, organizing, and reviewing code. Since four team members are developing 12 interconnected features using React, Express, and PostgreSQL, following consistent conventions helps keep the codebase readable, reduces avoidable bugs, and makes pull request reviews more efficient.</span></p><h2><span>2. Tools and Quality Checks</span></h2><ul><li><p><strong><span>ESLint:</span></strong><span> Used for static code analysis to identify unused variables, syntax issues, and potential bad practices in JavaScript and React files.</span></p></li><li><p><strong><span>Prettier:</span></strong><span> Ensures consistent indentation, quotation marks, semicolons, and line wrapping across all contributors.</span></p></li><li><p><strong><span>GitHub Pull Requests and Peer Reviews:</span></strong><span> Every feature branch is reviewed before merging to identify security vulnerabilities, edge cases, and coding-style inconsistencies.</span></p></li></ul><h2><span>3. Naming Conventions</span></h2>
Element | Convention | Examples from CampusConnect
-- | -- | --
Variables | camelCase | clubList, membershipStatus, tokenPayload
Functions | camelCase | registerStudent(), approveClubRequest(), leaveClub()
React Components | PascalCase | ClubDirectory, LoginForm, MembershipCard
Constants | UPPER_SNAKE_CASE | DEFAULT_ROLE, JWT_EXPIRY, MAX_CLUB_NAME_LENGTH
Backend Module Files | camelCase | authController.js, clubService.js, membershipRoutes.js
Database Tables | snake_case | users, clubs, club_memberships, events
Database Columns | snake_case | password_hash, is_active, created_at

<h2><span>4. Coding Rules and Examples</span></h2><h3><span>Rule 1: Use Meaningful Variable Names</span></h3><p><span>Avoid single-letter or vague identifiers that make it difficult to understand what data is being stored. Variable names should clearly describe their purpose.</span></p><p><strong><span>Poor:</span></strong></p><pre><code><span>const x = "student";
const data = await getClubs();</span></code></pre><p><strong><span>Better:</span></strong></p><pre><code><span>const defaultRole = "student";
const approvedClubs = await getApprovedClubs();</span></code></pre><h3><span>Rule 2: Use Descriptive Function Names</span></h3><p><span>Function names should clearly describe the actions they perform. Avoid generic names that do not communicate the function's purpose.</span></p><p><strong><span>Poor:</span></strong></p><pre><code><span>function check(user) {}</span></code></pre><p><strong><span>Better:</span></strong></p><pre><code><span>function isAccountActive(user) {
  return Boolean(user &amp;&amp; user.is_active);
}</span></code></pre><h3><span>Rule 3: Use Strict Equality Operators</span></h3><p><span>Always use strict equality operators (</span><code><span>===</span></code><span> and </span><code><span>!==</span></code><span>) instead of loose equality operators (</span><code><span>==</span></code><span> and </span><code><span>!=</span></code><span>). This prevents unexpected type-coercion issues, particularly when checking user roles and account statuses.</span></p><p><strong><span>Poor:</span></strong></p><pre><code><span>if (req.user.role == "campus_admin") {}</span></code></pre><p><strong><span>Better:</span></strong></p><pre><code><span>if (req.user.role === "campus_admin") {}</span></code></pre><h3><span>Rule 4: Keep Controllers, Services, and Queries Focused</span></h3><p><span>Route handlers and controllers should primarily handle HTTP request parsing, service calls, and response handling. Business logic, such as role restrictions and duplicate membership checks, should be implemented in the appropriate service and model layers.</span></p><p><strong><span>Example:</span></strong></p><pre><code><span>async function requestMembership(req, res, next) {
  try {
    const result = await membershipService.applyToClub(
      req.user.id,
      req.params.clubId
    );

    return res.status(201).json({
      success: true,
      membership: result
    });
  } catch (error) {
    next(error);
  }
}</span></code></pre><h3><span>Rule 5: Never Trust Client-Supplied Privileged Fields or Hardcode Secrets</span></h3><p><span>Public endpoints must never rely on client-supplied privileged fields, such as user roles. Newly registered users should receive the standard non-privileged role by default.</span></p><p><span>Sensitive information, including JWT secrets and database credentials, must be stored in environment variables rather than hardcoded in the source code.</span></p><p><strong><span>Poor:</span></strong></p><pre><code><span>const { fullName, email, password, role } = req.body;
const secret = "my_secret_key";</span></code></pre><p><strong><span>Better:</span></strong></p><pre><code><span>const { fullName, email, password } = req.body;
const assignedRole = "student";
const jwtSecret = process.env.JWT_SECRET;

if (!jwtSecret) {
  throw new Error("JWT_SECRET is not configured");
}</span></code></pre><h3><span>Rule 6: Handle Errors Consistently Without Exposing Internal Details</span></h3><p><span>Use appropriate HTTP status codes, such as </span><code><span>400</span></code><span>, </span><code><span>401</span></code><span>, </span><code><span>403</span></code><span>, </span><code><span>404</span></code><span>, and </span><code><span>409</span></code><span>, to handle errors consistently. Error responses should contain clear, user-friendly messages without exposing raw stack traces, database details, or other sensitive internal information.</span></p><p><strong><span>Example:</span></strong></p><pre><code><span>if (!user || !user.is_active) {
  return res.status(403).json({
    success: false,
    message: "Account is inactive or unauthorized."
  });
}</span></code></pre><h3><span>Rule 7: Document Important Functions and Non-Obvious Logic</span></h3><p><span>Important service functions, middleware, and complex database queries should include JSDoc-style comments. Documentation should explain parameters, return values, and relevant edge cases to make the code easier to understand and maintain.</span></p><p><strong><span>Example:</span></strong></p><pre><code><span>/**
 * Approves or rejects a pending club creation request.
 *
 * @param {number|string} clubId - Target club ID
 * @param {string} decision - Either 'approved' or 'rejected'
 * @param {number|string} adminId - Reviewing campus administrator ID
 * @returns {Promise&lt;Object&gt;} Updated club record
 */
async function reviewClubProposal(clubId, decision, adminId) {
  // Implementation details
}</span></code></pre><h2><span>5. Code Quality Workflow</span></h2><p><span>The following workflow is followed during feature development:</span></p><ol start="1"><li><p><span>Create a dedicated feature branch (e.g., </span><code><span>feat/f01-auth</span></code><span>, </span><code><span>feat/f02-clubs</span></code><span>, or </span><code><span>feat/f03-membership</span></code><span>).</span></p></li><li><p><span>Write modular and maintainable code following the naming conventions and coding rules described above.</span></p></li><li><p><span>Run ESLint and Prettier to check code quality and formatting.</span></p></li><li><p><span>Verify that environment files and sensitive credentials are excluded from version control through </span><code><span>.gitignore</span></code><span>.</span></p></li><li><p><span>Run unit and integration tests locally to identify potential issues.</span></p></li><li><p><span>Open a Pull Request on GitHub and request a peer review from another team member.</span></p></li><li><p><span>Address review feedback, including security improvements and query corrections, before merging the changes.</span></p></li></ol><h2><span>6. Applied Standards and Review Corrections</span></h2><p><span>During the code review of the F01 Authentication branch and ongoing F01–F03 development, the following coding-standard and security improvements were implemented:</span></p><p><strong><span>Prevented Privilege Escalation During Signup:</span></strong><span> Removed reliance on client-supplied role fields during public registration. Newly registered users are now assigned the standard non-privileged </span><code><span>student</span></code><span> role.</span></p><p><strong><span>Enforced JWT Secret Configuration:</span></strong><span> Removed fallback and hardcoded token secrets. The application now fails fast when </span><code><span>JWT_SECRET</span></code><span> is missing from the environment configuration.</span></p><p><strong><span>Improved Inactive Account and Token Validation:</span></strong><span> Added explicit checks to reject inactive accounts (</span><code><span>is_active === false</span></code><span>) and invalid or expired tokens during login and protected-route authentication.</span></p><p><strong><span>Standardized Database and API Formatting:</span></strong><span> Ensured that PostgreSQL table and column names follow </span><code><span>snake_case</span></code><span>, while Express and React variables, functions, and handlers follow </span><code><span>camelCase</span></code><span>.</span></p><h2><span>7. Status</span></h2><p><strong><span>Completed and actively followed</span></strong><span> throughout CampusConnect development and peer review activities. These coding standards are being applied across the F01–F12 implementation to maintain consistency, security, readability, and code quality.</span></p><!--EndFragment-->
</body>
</html>
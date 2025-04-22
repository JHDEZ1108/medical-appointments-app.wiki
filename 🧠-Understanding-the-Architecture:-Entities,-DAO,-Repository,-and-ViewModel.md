<html>
<body>
<h1>🧠 Understanding the Architecture: Entities, DAO, Repository, and ViewModel</h1>
<p>This project follows a clean, modular architecture using <strong>Room</strong> for database management. The following components are key to organizing the flow of data between the database and the user interface (UI):</p>
<hr>
<h2>🧩 Layer Responsibilities</h2>

Layer | What it is | Responsibility | Example
-- | -- | -- | --
Entity | A data class annotated with Room annotations | Represents a table in the SQLite database | UserEntity.kt, PatientEntity.kt
DAO (Data Access Object) | Interface with Room annotations | Defines database operations (CRUD) for a given Entity | insertUser(user: UserEntity)
Repository | A class that mediates between DAO and ViewModel | Encapsulates access logic and data transformation | UserRepository.getUserByEmail()
ViewModel | Lifecycle-aware class exposed to the UI | Retrieves data from the repository and prepares it for the UI | SessionViewModel.login(email, password)


<hr>
<h2>🔄 Data Flow Example: Login Process</h2>
<pre><code class="language-plaintext">LoginScreen → SessionViewModel → UserRepository → UserDao → UserEntity
</code></pre>
<ul>
<li>
<p><strong>LoginScreen</strong>: UI where the user enters credentials.</p>
</li>
<li>
<p><strong>SessionViewModel</strong>: Calls a method to validate credentials.</p>
</li>
<li>
<p><strong>UserRepository</strong>: Queries the <code inline="">UserDao</code>.</p>
</li>
<li>
<p><strong>UserDao</strong>: Retrieves the matching <code inline="">UserEntity</code> from the Room database.</p>
</li>
<li>
<p><strong>UserEntity</strong>: Contains the user information (email, password, userType, etc).</p>
</li>
</ul>
<hr>
<h2>💡 Why This Separation?</h2>
<ul>
<li>
<p>✅ <strong>Separation of concerns</strong>: Each component has a single responsibility.</p>
</li>
<li>
<p>🔄 <strong>Scalability</strong>: Easy to modify business logic without touching the UI.</p>
</li>
<li>
<p>🔐 <strong>Maintainability</strong>: Cleaner testable code and easier to debug.</p>
</li>
<li>
<p>🧪 <strong>Testability</strong>: DAOs and Repositories can be unit-tested independently of the UI.</p>
</li>
</ul>
<hr>
<h2>📌 Summary</h2>
<p>This architecture helps ensure a clear separation of logic, promotes reusable components, and enables better long-term maintainability of the codebase.</p>
</body></html><!--EndFragment-->
</body>
</html>
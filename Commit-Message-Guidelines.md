<html>
<body>
<!--StartFragment--><html><head></head><body>
<h1>🧾 Commit Message Guidelines</h1>
<p>We use the <strong><a href="https://www.conventionalcommits.org/en/v1.0.0/">Conventional Commits</a></strong> standard to keep a clean and automatable Git history.</p>
<h2>📐 Format</h2>
<pre><code>&lt;type&gt;[optional scope]: &lt;short description&gt;

[optional body]

[optional footer]
</code></pre>
<h3>Example:</h3>
<pre><code class="language-bash">feat(auth): add Google login integration

BREAKING CHANGE: removed legacy auth endpoint
</code></pre>
<hr>
<h2>🔠 Types</h2>

Type | Use case
-- | --
feat | New feature
fix | Bug fix
docs | Documentation only
style | Formatting, no logic change
refactor | Code change, no behavior change
test | Adding or updating tests
chore | Maintenance (e.g., deps, configs)
build | Build-related changes (Gradle, versions)
ci | CI/CD config changes


<hr>
<h2>🧩 Scope (Optional)</h2>
<p>Use a scope to indicate the area affected:</p>
<pre><code>feat(ui): redesign login screen
fix(theme): fix dark mode contrast
</code></pre>
<p>Common scopes: <code inline="">ui</code>, <code inline="">auth</code>, <code inline="">theme</code>, <code inline="">api</code>, <code inline="">build</code>, <code inline="">config</code></p>
<hr>
<h2>✅ Best Practices</h2>
<ul>
<li>
<p>Use <strong>present tense</strong>: <em>"add"</em>, not <em>"added"</em></p>
</li>
<li>
<p>Keep descriptions under <strong>100 characters</strong></p>
</li>
<li>
<p>Use <strong>imperative mood</strong>: <em>"fix crash"</em>, not <em>"fixed crash"</em></p>
</li>
<li>
<p>Use <code inline="">BREAKING CHANGE:</code> in the footer if needed</p>
</li>
</ul>
<hr>
<h2>🧪 Quick Examples</h2>
<pre><code class="language-bash">feat(ui): add login screen layout
fix(auth): handle null credentials
style(theme): update color palette
chore(deps): update Gradle dependencies
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>

---

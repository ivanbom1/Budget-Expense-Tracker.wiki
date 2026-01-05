<html>
<body>
<!--StartFragment--><h1 data-start="304" data-end="335">User Routes (<code data-start="319" data-end="334">userRoutes.py</code>)</h1>
<h2 data-start="337" data-end="348">Overview</h2>
<p data-start="350" data-end="462">This page documents the <strong data-start="374" data-end="389">User Routes</strong> implementation in the backend of the <strong data-start="427" data-end="453">Budget Expense Tracker</strong> project.</p>
<p data-start="464" data-end="674">The <code data-start="468" data-end="483">userRoutes.py</code> file defines all HTTP endpoints related to <strong data-start="527" data-end="546">user operations</strong> and connects them to the corresponding controller methods.<br data-start="605" data-end="608">
It uses Flask <strong data-start="622" data-end="636">Blueprints</strong> to keep routing modular and scalable.</p>
<hr data-start="676" data-end="679">
<h2 data-start="681" data-end="697">File Location</h2>
<pre class="overflow-visible! px-0!" data-start="699" data-end="736"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>back-end/routes/userRoutes.py
</span></span></code></div></div></pre>
<hr data-start="738" data-end="741">
<h2 data-start="743" data-end="753">Purpose</h2>
<p data-start="755" data-end="792">The purpose of <code data-start="770" data-end="785">userRoutes.py</code> is to:</p>
<ul data-start="794" data-end="919">
<li data-start="794" data-end="829">
<p data-start="796" data-end="829">Define user-related API endpoints</p>
</li>
<li data-start="830" data-end="869">
<p data-start="832" data-end="869">Map HTTP requests to controller logic</p>
</li>
<li data-start="870" data-end="919">
<p data-start="872" data-end="919">Keep routing logic separate from business logic</p>
</li>
</ul>
<p data-start="921" data-end="987">This file does <strong data-start="936" data-end="943">not</strong> contain database logic or validation logic.</p>
<hr data-start="989" data-end="992">
<h2 data-start="994" data-end="1023">User Routes Implementation</h2>
<pre class="overflow-visible! px-0!" data-start="1025" data-end="1655"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> flask </span><span><span class="hljs-keyword">import</span></span><span> Blueprint
</span><span><span class="hljs-keyword">from</span></span><span> ..controllers.userController </span><span><span class="hljs-keyword">import</span></span><span> UserController

user_routes = Blueprint(</span><span><span class="hljs-string">"user_routes"</span></span><span>, __name__)

</span><span><span class="hljs-meta">@user_routes.route(<span class="hljs-params"><span class="hljs-string">"/&lt;int:user_id&gt;"</span></span></span></span><span>, methods=[</span><span><span class="hljs-string">"GET"</span></span><span>])
</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">get_user</span></span><span>(</span><span><span class="hljs-params">user_id</span></span><span>):
    </span><span><span class="hljs-keyword">return</span></span><span> UserController.get_user(user_id)

</span><span><span class="hljs-meta">@user_routes.route(<span class="hljs-params"><span class="hljs-string">"/"</span></span></span></span><span>, methods=[</span><span><span class="hljs-string">"POST"</span></span><span>])
</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">create_user</span></span><span>():
    </span><span><span class="hljs-keyword">return</span></span><span> UserController.create_user()

</span><span><span class="hljs-meta">@user_routes.route(<span class="hljs-params"><span class="hljs-string">"/&lt;int:user_id&gt;"</span></span></span></span><span>, methods=[</span><span><span class="hljs-string">"PUT"</span></span><span>])
</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">update_user</span></span><span>(</span><span><span class="hljs-params">user_id</span></span><span>):
    </span><span><span class="hljs-keyword">return</span></span><span> UserController.update_user(user_id)

</span><span><span class="hljs-meta">@user_routes.route(<span class="hljs-params"><span class="hljs-string">"/&lt;int:user_id&gt;"</span></span></span></span><span>, methods=[</span><span><span class="hljs-string">"DELETE"</span></span><span>])
</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">delete_user</span></span><span>(</span><span><span class="hljs-params">user_id</span></span><span>):
    </span><span><span class="hljs-keyword">return</span></span><span> UserController.delete_user(user_id)
</span></span></code></div></div></pre>
<hr data-start="1657" data-end="1660">
<h2 data-start="1662" data-end="1678">API Endpoints</h2>
<p data-start="1680" data-end="1741">All user routes are registered under the following base path:</p>
<pre class="overflow-visible! px-0!" data-start="1743" data-end="1761"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>/api/users
</span></span></code></div></div></pre>
Available Endpoints
POST    /api/users
GET     /api/users/<user_id>
PUT     /api/users/<user_id>
DELETE  /api/users/<user_id>


Endpoint descriptions:

POST /api/users
Create a new user.

GET /api/users/<user_id>
Retrieve a user by their ID.

PUT /api/users/<user_id>
Update an existing user.

DELETE /api/users/<user_id>
Delete a user by ID.

</div></div>
<hr data-start="2081" data-end="2084">
<h2 data-start="2086" data-end="2111">Controller Integration</h2>
<p data-start="2113" data-end="2177">Each route forwards the request to a method in <code data-start="2160" data-end="2176">UserController</code>.</p>
<p data-start="2179" data-end="2205">Mapped controller methods:</p>
<ul data-start="2206" data-end="2295">
<li data-start="2206" data-end="2227">
<p data-start="2208" data-end="2227"><code data-start="2208" data-end="2227">get_user(user_id)</code></p>
</li>
<li data-start="2228" data-end="2245">
<p data-start="2230" data-end="2245"><code data-start="2230" data-end="2245">create_user()</code></p>
</li>
<li data-start="2246" data-end="2270">
<p data-start="2248" data-end="2270"><code data-start="2248" data-end="2270">update_user(user_id)</code></p>
</li>
<li data-start="2271" data-end="2295">
<p data-start="2273" data-end="2295"><code data-start="2273" data-end="2295">delete_user(user_id)</code></p>
</li>
</ul>
<p data-start="2297" data-end="2337">This ensures a clean separation between:</p>
<ul data-start="2338" data-end="2388">
<li data-start="2338" data-end="2352">
<p data-start="2340" data-end="2352">HTTP routing</p>
</li>
<li data-start="2353" data-end="2371">
<p data-start="2355" data-end="2371">Request handling</p>
</li>
<li data-start="2372" data-end="2388">
<p data-start="2374" data-end="2388">Business logic</p>
</li>
</ul>
<hr data-start="2390" data-end="2393">
<h2 data-start="2395" data-end="2420">Blueprint Registration</h2>
<p data-start="2422" data-end="2496">The user routes are registered in the Flask application using a Blueprint:</p>
<pre class="overflow-visible! px-0!" data-start="2498" data-end="2572"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>app.register_blueprint(user_routes, url_prefix=</span><span><span class="hljs-string">"/api/users"</span></span><span>)
</span></span></code></div></div></pre>
<p data-start="2574" data-end="2657">This allows the user routes to be maintained independently from other route groups.</p><!--EndFragment-->
</body>
</html>
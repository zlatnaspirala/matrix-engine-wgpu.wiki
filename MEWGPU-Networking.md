
 <html>
<body>
<!--StartFragment--><h1 data-start="89" data-end="124">Networking Support (Since v1.7.0)</h1>
<p data-start="126" data-end="367">The engine includes <strong data-start="146" data-end="177">built-in networking support</strong> starting from version <strong data-start="200" data-end="209">1.7.0</strong>.<br data-start="210" data-end="213">
Network communication is powered by <strong data-start="249" data-end="259">WebRTC</strong>, using <strong data-start="267" data-end="289">OpenVidu + Kurento</strong> as the signaling and media backend.<br data-start="325" data-end="328">
This setup provides stable support for:</p>
<ul data-start="369" data-end="451">
<li data-start="369" data-end="390">
<p data-start="371" data-end="390">Real-time streaming</p>
</li>
<li data-start="391" data-end="415">
<p data-start="393" data-end="415">Data channel messaging</p>
</li>
<li data-start="416" data-end="451">
<p data-start="418" data-end="451">Multiplayer state synchronization</p>
</li>
</ul>
<p data-start="453" data-end="489">You can find a working example in:</p>
<pre class="overflow-visible!" data-start="490" data-end="519"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>./examples/games/rpg/
</span></span></code></div></div></pre>
<hr data-start="521" data-end="524">
<h2 data-start="526" data-end="537">Overview</h2>
<p data-start="539" data-end="643">Networking is integrated at the engine level and can be enabled directly on the application root object.</p>
<pre class="overflow-visible!" data-start="645" data-end="937"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span>app.</span><span><span class="hljs-property">net</span></span><span> = </span><span><span class="hljs-keyword">new</span></span><span> </span><span><span class="hljs-title class_">MatrixStream</span></span><span>({
  </span><span><span class="hljs-attr">active</span></span><span>: </span><span><span class="hljs-literal">true</span></span><span>,
  </span><span><span class="hljs-attr">domain</span></span><span>: </span><span><span class="hljs-string">"maximumroulette.com"</span></span><span>,
  </span><span><span class="hljs-attr">port</span></span><span>: </span><span><span class="hljs-number">2020</span></span><span>,
  </span><span><span class="hljs-attr">sessionName</span></span><span>: </span><span><span class="hljs-string">"forestOfHollowBlood-free-for-all"</span></span><span>,
  </span><span><span class="hljs-attr">resolution</span></span><span>: </span><span><span class="hljs-string">"160x240"</span></span><span>,
  </span><span><span class="hljs-attr">isDataOnly</span></span><span>: urlQuery.</span><span><span class="hljs-property">camera</span></span><span> || urlQuery.</span><span><span class="hljs-property">audio</span></span><span> ? </span><span><span class="hljs-literal">false</span></span><span> : </span><span><span class="hljs-literal">true</span></span><span>,
  </span><span><span class="hljs-attr">customData</span></span><span>: forestOfHollowBlood.</span><span><span class="hljs-property">player</span></span><span>.</span><span><span class="hljs-property">data</span></span><span>,
});
</span></span></code></div></div></pre>
<h3 data-start="939" data-end="955"><code data-start="943" data-end="955">customData</code></h3>
<p data-start="957" data-end="1103">The <code data-start="961" data-end="973">customData</code> field lets you attach metadata that will be sent during the <strong data-start="1034" data-end="1056">connection-created</strong> event.<br data-start="1063" data-end="1066">
This is optional and can be used for:</p>
<ul data-start="1105" data-end="1174">
<li data-start="1105" data-end="1126">
<p data-start="1107" data-end="1126">Player profile data</p>
</li>
<li data-start="1127" data-end="1144">
<p data-start="1129" data-end="1144">Hero attributes</p>
</li>
<li data-start="1145" data-end="1167">
<p data-start="1147" data-end="1167">Team or faction info</p>
</li>
<li data-start="1168" data-end="1174">
<p data-start="1170" data-end="1174">Etc.</p>
</li>
</ul>
<blockquote data-start="1176" data-end="1309">
<p data-start="1178" data-end="1309"><strong data-start="1178" data-end="1187">Note:</strong> Camera and microphone are not required.<br data-start="1227" data-end="1230">
The engine works in <strong data-start="1250" data-end="1263">data-only</strong> networking mode if <code data-start="1283" data-end="1301">isDataOnly: true</code> is set.</p>
</blockquote>
<hr data-start="1311" data-end="1314">
<h2 data-start="1316" data-end="1340">Syncing Scene Objects</h2>
<p data-start="1342" data-end="1432">To synchronize objects across clients, assign networking flags to those object properties:</p>
<pre class="overflow-visible!" data-start="1434" data-end="1552"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span><span class="hljs-comment">// Sync position with a remote object of the same name</span></span><span>
sceneObject.</span><span><span class="hljs-property">position</span></span><span>.</span><span><span class="hljs-property">netObject</span></span><span> = sceneObject[</span><span><span class="hljs-number">0</span></span><span>].</span><span><span class="hljs-property">name</span></span><span>;
</span></span></code></div></div></pre>
<p data-start="1554" data-end="1665">Rotation synchronization is currently <strong data-start="1592" data-end="1606">axis-based</strong>, which is efficient and lightweight for real-time updates:</p>
<pre class="overflow-visible!" data-start="1667" data-end="1723"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span>sceneObject.</span><span><span class="hljs-property">rotation</span></span><span>.</span><span><span class="hljs-property">emitY</span></span><span> = sceneObject.</span><span><span class="hljs-property">name</span></span><span>;
</span></span></code></div></div></pre>
<hr data-start="1725" data-end="1728">
<h2 data-start="1730" data-end="1772">Handling Local vs. Remote Object Naming</h2>
<p data-start="1774" data-end="1924">In some cases, the same object may appear differently on another client<br data-start="1845" data-end="1848">
(for example, a <strong data-start="1864" data-end="1876">friendly</strong> unit on one side is an <strong data-start="1900" data-end="1909">enemy</strong> on the other).</p>
<pre class="overflow-visible!" data-start="1926" data-end="2092"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span>sceneObject.</span><span><span class="hljs-property">position</span></span><span>.</span><span><span class="hljs-property">netObject</span></span><span> = sceneObject[</span><span><span class="hljs-number">0</span></span><span>].</span><span><span class="hljs-property">name</span></span><span>; </span><span><span class="hljs-comment">// Required</span></span><span>
sceneObject.</span><span><span class="hljs-property">position</span></span><span>.</span><span><span class="hljs-property">remoteName</span></span><span> = sceneObjecOposite[</span><span><span class="hljs-number">0</span></span><span>].</span><span><span class="hljs-property">name</span></span><span>; </span><span><span class="hljs-comment">// Name used on remote client</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2094" data-end="2123">This instructs the engine to:</p>
<ul data-start="2125" data-end="2241">
<li data-start="2125" data-end="2172">
<p data-start="2127" data-end="2172"><strong data-start="2127" data-end="2135">Send</strong> updates under your local object name</p>
</li>
<li data-start="2173" data-end="2241">
<p data-start="2175" data-end="2241"><strong data-start="2175" data-end="2184">Apply</strong> updates on the remote side using a different object name</p>
</li>
</ul>
<hr data-start="2243" data-end="2246">
<h2 data-start="2248" data-end="2258">Summary</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
<pre>
Feature                         | Support | Notes
--------------------------------| ------- |---------------------------------
WebRTC Networking               |   ✅   | Powered by OpenVidu middleware
Data-Only Mode                  |   ✅   | No camera or microphone required
Object Position Sync            |   ✅   | Automatic via netObject
Object Rotation Sync            |   ✅   | Axis-based rotation replication
Custom Metadata                 |   ✅   | Via customData field
Role Mirroring (Local ↔ Remote) |   ✅   | Using remoteName
</pre>
</div></div><!--EndFragment-->
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Documentation - SolunIP Labs</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
      line-height: 1.6;
      color: #FFFFFF;
      background: #0b1220;
    }
    
    /* Header */
    header {
      background: rgba(44, 62, 80, 0.95);
      padding: 20px 0;
      position: sticky;
      top: 0;
      z-index: 100;
      backdrop-filter: blur(10px);
      border-bottom: 1px solid rgba(253, 184, 19, 0.2);
    }
    
    .header-content {
      max-width: 1400px;
      margin: 0 auto;
      padding: 0 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    
    .logo-area {
      display: flex;
      align-items: center;
      gap: 12px;
      text-decoration: none;
    }
    
    .logo {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: linear-gradient(90deg, #FDB813 50%, #2C3E50 50%);
      box-shadow: 0 4px 12px rgba(253, 184, 19, 0.3);
    }
    
    .brand-name {
      font-size: 20px;
      font-weight: 700;
      color: #FFFFFF;
    }
    
    .brand-name .solar { color: #FDB813; }
    .brand-name .lunar { color: #6ea8fe; }
    
    .nav-links {
      display: flex;
      gap: 20px;
    }
    
    .nav-links a {
      color: #95A5A6;
      text-decoration: none;
      transition: color 0.3s;
    }
    
    .nav-links a:hover {
      color: #FDB813;
    }
    
    /* Main Layout */
    .docs-container {
      max-width: 1400px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: 280px 1fr;
      gap: 40px;
      padding: 40px 20px;
    }
    
    /* Sidebar TOC */
    .toc {
      position: sticky;
      top: 100px;
      height: fit-content;
      max-height: calc(100vh - 120px);
      overflow-y: auto;
      background: rgba(44, 62, 80, 0.4);
      padding: 20px;
      border-radius: 12px;
      border: 1px solid rgba(253, 184, 19, 0.1);
    }
    
    .toc h3 {
      color: #FDB813;
      margin-bottom: 15px;
      font-size: 16px;
    }
    
    .toc ul {
      list-style: none;
    }
    
    .toc li {
      margin-bottom: 8px;
    }
    
    .toc a {
      color: #95A5A6;
      text-decoration: none;
      font-size: 14px;
      transition: all 0.3s;
      display: block;
      padding: 4px 0;
    }
    
    .toc a:hover {
      color: #FDB813;
      padding-left: 8px;
    }
    
    .toc li ul {
      margin-left: 15px;
      margin-top: 5px;
    }
    
    /* Content */
    .content {
      max-width: 800px;
    }
    
    .content h1 {
      font-size: 36px;
      color: #FDB813;
      margin-bottom: 10px;
    }
    
    .content h2 {
      font-size: 28px;
      color: #FDB813;
      margin-top: 40px;
      margin-bottom: 15px;
      padding-bottom: 10px;
      border-bottom: 1px solid rgba(253, 184, 19, 0.2);
    }
    
    .content h3 {
      font-size: 22px;
      color: #6ea8fe;
      margin-top: 30px;
      margin-bottom: 12px;
    }
    
    .content h4 {
      font-size: 18px;
      color: #FFFFFF;
      margin-top: 20px;
      margin-bottom: 10px;
    }
    
    .content p {
      margin-bottom: 15px;
      color: #e7ecf5;
    }
    
    .content ul, .content ol {
      margin-bottom: 15px;
      margin-left: 30px;
      color: #e7ecf5;
    }
    
    .content li {
      margin-bottom: 8px;
    }
    
    .content code {
      background: rgba(44, 62, 80, 0.6);
      padding: 2px 6px;
      border-radius: 4px;
      color: #FDB813;
      font-family: 'Courier New', monospace;
      font-size: 14px;
    }
    
    .content pre {
      background: rgba(44, 62, 80, 0.6);
      padding: 15px;
      border-radius: 8px;
      border: 1px solid rgba(253, 184, 19, 0.2);
      overflow-x: auto;
      margin-bottom: 20px;
    }
    
    .content pre code {
      background: none;
      padding: 0;
      color: #e7ecf5;
    }
    
    .content table {
      width: 100%;
      margin-bottom: 20px;
      border-collapse: collapse;
    }
    
    .content th, .content td {
      padding: 12px;
      border: 1px solid rgba(149, 165, 166, 0.3);
      text-align: left;
    }
    
    .content th {
      background: rgba(44, 62, 80, 0.6);
      color: #FDB813;
      font-weight: 600;
    }
    
    .content td {
      background: rgba(44, 62, 80, 0.3);
    }
    
    .callout {
      background: rgba(253, 184, 19, 0.1);
      border-left: 4px solid #FDB813;
      padding: 15px;
      margin-bottom: 20px;
      border-radius: 4px;
    }
    
    .callout.info {
      background: rgba(110, 168, 254, 0.1);
      border-left-color: #6ea8fe;
    }
    
    .callout.warning {
      background: rgba(255, 193, 7, 0.1);
      border-left-color: #ffc107;
    }
    
    /* Footer */
    footer {
      background: #2C3E50;
      padding: 40px 20px 20px;
      margin-top: 60px;
      border-top: 1px solid rgba(253, 184, 19, 0.2);
      text-align: center;
      color: #95A5A6;
    }
    
    /* Mobile */
    @media (max-width: 768px) {
      .docs-container {
        grid-template-columns: 1fr;
      }
      
      .toc {
        position: static;
        max-height: none;
        margin-bottom: 30px;
      }
    }
    
    /* Smooth scroll */
    html {
      scroll-behavior: smooth;
    }
  </style>
</head>
<body>
  <!-- Header -->
  <header>
    <div class="header-content">
      <a href="/" class="logo-area">
        <div class="logo"></div>
        <div class="brand-name">
          <span class="solar">Solun</span><span class="lunar">IP</span> Labs
        </div>
      </a>
      <nav class="nav-links">
        <a href="/">Home</a>
        <a href="/app">Launch Tool</a>
        <a href="/docs">Documentation</a>
      </nav>
    </div>
  </header>

  <!-- Main Content -->
  <div class="docs-container">
    <!-- Table of Contents -->
    <aside class="toc">
      <h3>📚 Contents</h3>
      <ul>
        <li><a href="#overview">Overview</a></li>
        <li><a href="#features">Features</a></li>
        <li><a href="#getting-started">Getting Started</a></li>
        <li><a href="#how-it-works">How It Works</a>
          <ul>
            <li><a href="#data-flow">Data Flow</a></li>
            <li><a href="#processing-modes">Processing Modes</a></li>
          </ul>
        </li>
        <li><a href="#setup-guide">Setup Guide</a>
          <ul>
            <li><a href="#basic-setup">Basic Setup</a></li>
            <li><a href="#advanced-setup">Advanced Setup</a></li>
          </ul>
        </li>
        <li><a href="#user-guide">User Guide</a>
          <ul>
            <li><a href="#manual-mode">Manual Mode</a></li>
            <li><a href="#csv-mode">CSV Mode</a></li>
          </ul>
        </li>
        <li><a href="#scoring-system">Scoring System</a>
          <ul>
            <li><a href="#score-meanings">Score Meanings</a></li>
            <li><a href="#algorithms">Algorithms</a></li>
          </ul>
        </li>
        <li><a href="#api-reference">API Reference</a></li>
        <li><a href="#troubleshooting">Troubleshooting</a></li>
        <li><a href="#advanced-usage">Advanced Usage</a></li>
        <li><a href="#faq">FAQ</a></li>
        <li><a href="#support">Support & Contact</a></li>
      </ul>
    </aside>

    <!-- Content -->
    <main class="content">
      <h1 id="overview">📖 SolunIP Labs Documentation</h1>
      <p><strong>Illuminate the Unseen Web</strong></p>
      <p>Welcome to the SolunIP Labs documentation. This guide will help you get the most out of our free IP enrichment and contact validation tool.</p>

      <div class="callout">
        <strong>🎯 Quick Links:</strong>
        <ul>
          <li><a href="/app" style="color: #FDB813;">Launch the Tool →</a></li>
          <li><a href="https://ipinfo.io/signup" style="color: #FDB813;">Get Free IPinfo API Key →</a></li>
          <li><a href="https://github.com/yourusername/solunip-labs" style="color: #FDB813;">View on GitHub →</a></li>
        </ul>
      </div>

      <!-- Overview -->
      <h2 id="features">✨ Features</h2>
      
      <h3>IP Enrichment</h3>
      <ul>
        <li><strong>Geolocation Data:</strong> City, region, country, coordinates, timezone (99%+ accurate)</li>
        <li><strong>Company Detection:</strong> Organization name, ASN, ISP</li>
        <li><strong>Network Intelligence:</strong> Hostname, carrier, connection type</li>
      </ul>

      <h3>Email-Company Validation</h3>
      <ul>
        <li><strong>AI-Powered Scoring:</strong> 7 matching algorithms (exact, substring, acronym, etc.)</li>
        <li><strong>Confidence Scores:</strong> 0.0 to 1.0 rating with detailed reasoning</li>
        <li><strong>Freemail Detection:</strong> Identify Gmail, Yahoo, Outlook, etc.</li>
      </ul>

      <h3>Privacy & Security</h3>
      <ul>
        <li><strong>Browser-Only Processing:</strong> Zero data storage, GDPR compliant</li>
        <li><strong>VPN/Proxy Detection:</strong> Flag suspicious traffic</li>
        <li><strong>Private IP Blocking:</strong> Prevent network reconnaissance</li>
        <li><strong>Secure Architecture:</strong> CORS validation, rate limiting</li>
      </ul>

      <h3>Workflow</h3>
      <ul>
        <li><strong>Batch Processing:</strong> Handle 100s-1000s of IPs at once</li>
        <li><strong>CRM-Ready Export:</strong> CSV format (Salesforce, HubSpot, any CRM)</li>
        <li><strong>Lightning Fast:</strong> Validate 100+ leads in 60 seconds</li>
        <li><strong>Smart Filtering:</strong> Sort and filter by any field</li>
      </ul>

      <!-- Getting Started -->
      <h2 id="getting-started">🚀 Getting Started</h2>
      
      <h3>Prerequisites</h3>
      <ul>
        <li>Modern browser (Chrome, Firefox, Safari, Edge)</li>
        <li>Free IPinfo API token (<a href="https://ipinfo.io/signup" style="color: #FDB813;">Get one here</a> - 50k requests/month)</li>
        <li>CSV file with contact data (optional)</li>
      </ul>

      <h3>5-Minute Quick Start</h3>
      
      <h4>Step 1: Get Your API Token</h4>
      <ol>
        <li>Sign up at <a href="https://ipinfo.io/signup" style="color: #FDB813;">ipinfo.io/signup</a></li>
        <li>Verify your email</li>
        <li>Go to dashboard: <a href="https://ipinfo.io/account" style="color: #FDB813;">ipinfo.io/account</a></li>
        <li>Copy your API token (looks like: <code>abc123def456...</code>)</li>
      </ol>

      <h4>Step 2: Visit the Tool</h4>
      <p>Navigate to <a href="/app" style="color: #FDB813;">soluniplabs.com/app</a></p>

      <h4>Step 3: Choose Your Method</h4>
      <p><strong>Option A: Manual Input</strong></p>
      <pre><code>1. Click "Manual Input" tab
2. Paste IP addresses (one per line):
   8.8.8.8
   1.1.1.1
   76.37.32.66
3. Click "Enrich"
4. Export results</code></pre>

      <p><strong>Option B: CSV Upload</strong></p>
      <pre><code>1. Click "CSV Upload" tab
2. Upload CSV with columns: Email, Company, IP
3. Click "Enrich"
4. Review validation scores
5. Export enriched data</code></pre>

      <div class="callout info">
        <strong>💡 Tip:</strong> The tool will ask for your API token on first use. It's stored in your browser's session storage (not on our servers).
      </div>

      <!-- How It Works -->
      <h2 id="how-it-works">🧠 How It Works</h2>

      <h3 id="data-flow">Data Flow</h3>
      <pre><code>┌─────────────────┐
│   User Browser  │
│  (soluniplabs)  │
└────────┬────────┘
         │
         │ HTTPS Request
         ▼
┌─────────────────┐
│ Cloudflare WAF  │  ← Bot detection, rate limiting
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Cloudflare      │  ← CORS validation
│ Worker (Proxy)  │     Rate limiting (100/10min)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  IPinfo API     │  ← Geolocation (99%+ accurate)
└─────────────────┘</code></pre>

      <h3 id="processing-modes">Processing Modes</h3>
      
      <h4>Manual Mode</h4>
      <p><strong>Best for:</strong> Quick lookups (1-50 IPs), testing, no email validation needed</p>
      <p><strong>Input:</strong> Plain text IP addresses (one per line)</p>
      <p><strong>Output:</strong> Geolocation + company data</p>

      <h4>CSV Mode</h4>
      <p><strong>Best for:</strong> Form submissions, lead lists, email-company validation</p>
      <p><strong>Input:</strong> CSV with Email, Company, IP columns</p>
      <p><strong>Output:</strong> Full enrichment + validation scores</p>

      <!-- Setup Guide -->
      <h2 id="setup-guide">⚙️ Setup Guide</h2>

      <h3 id="basic-setup">Basic Setup (5 Minutes)</h3>
      
      <h4>1. Create IPinfo Account</h4>
      <ul>
        <li>Visit: <a href="https://ipinfo.io/signup" style="color: #FDB813;">ipinfo.io/signup</a></li>
        <li>Enter email and password</li>
        <li>Verify email</li>
        <li>Free tier: 50,000 requests/month</li>
      </ul>

      <h4>2. Get Your Token</h4>
      <ul>
        <li>Login to IPinfo dashboard</li>
        <li>Navigate to "Tokens" section</li>
        <li>Copy your default token</li>
        <li>Keep it secure (don't share publicly)</li>
      </ul>

      <h4>3. Use the Tool</h4>
      <ul>
        <li>Go to <a href="/app" style="color: #FDB813;">soluniplabs.com/app</a></li>
        <li>Paste token when prompted</li>
        <li>Start enriching!</li>
      </ul>

      <div class="callout warning">
        <strong>⚠️ Important:</strong> Your API token is stored in browser session storage (not localStorage). It's cleared when you close the tab.
      </div>

      <h3 id="advanced-setup">Advanced Setup (Optional)</h3>

      <h4>Self-Hosting the Worker</h4>
      <p>Want to run your own Cloudflare Worker proxy? See our <a href="https://github.com/yourusername/solunip-labs" style="color: #FDB813;">GitHub repository</a> for instructions.</p>

      <h4>Upgrading IPinfo Plan</h4>
      <p>Need more than 50k requests/month?</p>
      <ul>
        <li><strong>Basic:</strong> $30/month - 250k requests</li>
        <li><strong>Standard:</strong> $99/month - 500k requests</li>
        <li><strong>Business:</strong> $249/month - 1M requests</li>
      </ul>

      <!-- User Guide -->
      <h2 id="user-guide">📚 User Guide</h2>

      <h3 id="manual-mode">Manual Mode</h3>

      <h4>When to Use</h4>
      <ul>
        <li>Quick IP lookups (1-50 addresses)</li>
        <li>Testing and debugging</li>
        <li>No email validation needed</li>
        <li>Investigating specific IPs</li>
      </ul>

      <h4>Input Format</h4>
      <pre><code>8.8.8.8
1.1.1.1
76.37.32.66
208.67.222.222</code></pre>

      <div class="callout warning">
        <strong>⚠️ Invalid Formats:</strong>
        <ul>
          <li>❌ Comma-separated: <code>8.8.8.8, 1.1.1.1</code></li>
          <li>❌ Private IPs: <code>192.168.1.1</code> (blocked for security)</li>
          <li>❌ Invalid format: <code>999.999.999.999</code></li>
        </ul>
      </div>

      <h4>Results</h4>
      <p>You'll see a table with:</p>
      <table>
        <thead>
          <tr>
            <th>Column</th>
            <th>Description</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>IP</td>
            <td>Original IP address</td>
          </tr>
          <tr>
            <td>City</td>
            <td>City name</td>
          </tr>
          <tr>
            <td>Region</td>
            <td>State/province</td>
          </tr>
          <tr>
            <td>Country</td>
            <td>Country code (US, CA, etc.)</td>
          </tr>
          <tr>
            <td>Organization</td>
            <td>ISP or company name</td>
          </tr>
          <tr>
            <td>Timezone</td>
            <td>IANA timezone</td>
          </tr>
        </tbody>
      </table>

      <h3 id="csv-mode">CSV Mode</h3>

      <h4>Required Columns</h4>
      <p>Your CSV must include these three columns:</p>
      <table>
        <thead>
          <tr>
            <th>Column</th>
            <th>Accepted Names</th>
            <th>Example</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Email</td>
            <td>Email, Email Address, email</td>
            <td>john@acme.com</td>
          </tr>
          <tr>
            <td>Company</td>
            <td>Company, Company Name, company</td>
            <td>Acme Corp</td>
          </tr>
          <tr>
            <td>IP</td>
            <td>IP, IP Address, ip_address</td>
            <td>76.37.32.66</td>
          </tr>
        </tbody>
      </table>

      <h4>Example CSV</h4>
      <pre><code>First Name,Last Name,Email,Job Title,Company,IP
John,Doe,john@acmecorp.com,VP Marketing,Acme Corp,76.37.32.66
Jane,Smith,jane@example.com,Sales Dir,Example Inc,208.67.222.222</code></pre>

      <h4>Upload Process</h4>
      <ol>
        <li>Click "CSV Upload" tab</li>
        <li>Drag & drop or click to browse</li>
        <li>Preview shows first 5 rows</li>
        <li>Tool auto-detects columns</li>
        <li>Click "Enrich" to start</li>
        <li>Progress bar shows status</li>
        <li>Review results table</li>
        <li>Export enriched CSV</li>
      </ol>

      <!-- Scoring System -->
      <h2 id="scoring-system">📊 Scoring System</h2>

      <h3 id="score-meanings">What Scores Mean</h3>

      <table>
        <thead>
          <tr>
            <th>Score</th>
            <th>Quality</th>
            <th>Recommendation</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>1.0</td>
            <td>Perfect match</td>
            <td>✅ High confidence - proceed</td>
          </tr>
          <tr>
            <td>0.9</td>
            <td>Very strong</td>
            <td>✅ High confidence - proceed</td>
          </tr>
          <tr>
            <td>0.8</td>
            <td>Strong</td>
            <td>✅ Likely valid - proceed</td>
          </tr>
          <tr>
            <td>0.75</td>
            <td>Good</td>
            <td>✅ Probably valid</td>
          </tr>
          <tr>
            <td>0.7</td>
            <td>Moderate</td>
            <td>⚠️ Review recommended</td>
          </tr>
          <tr>
            <td>0.6</td>
            <td>Weak</td>
            <td>⚠️ Review required</td>
          </tr>
          <tr>
            <td>0.0</td>
            <td>No match</td>
            <td>🚫 High risk - investigate</td>
          </tr>
        </tbody>
      </table>

      <h3 id="algorithms">Matching Algorithms</h3>

      <h4>Score 1.0 - Exact Match</h4>
      <p>Email domain exactly matches company name (normalized)</p>
      <pre><code>Company: "Acme Corp"
Email: john@acmecorp.com
→ "acme" == "acme" → Score: 1.0</code></pre>

      <h4>Score 0.9 - Substring Match</h4>
      <p>Company name appears within domain or vice versa</p>
      <pre><code>Company: "Fenner"
Email: dan@fennerppd.com
→ "fenner" in "fennerppd" → Score: 0.9</code></pre>

      <h4>Score 0.8 - Sequential Tokens</h4>
      <p>All company words appear in domain in order</p>
      <pre><code>Company: "Park Aerospace Corp"
Email: info@parkaerospace.com
→ Words in order → Score: 0.8</code></pre>

      <h4>Score 0.75 - Acronym Match</h4>
      <p>Domain contains acronym from company initials</p>
      <pre><code>Company: "Elite Advanced Polymers"
Email: contact@eliteap.com
→ EAP → "eliteap" → Score: 0.75</code></pre>

      <h4>Score 0.7 - High Token Overlap</h4>
      <p>Significant word overlap between domain and company</p>
      <pre><code>Company: "Global Tech Solutions"
Email: sales@globaltechsol.com
→ High overlap → Score: 0.7</code></pre>

      <h4>Score 0.6 - Partial Overlap</h4>
      <p>Some words match between domain and company</p>
      <pre><code>Company: "ABC Manufacturing"
Email: admin@abcmfg.com
→ Some overlap → Score: 0.6</code></pre>

      <h4>Score 0.0 - No Match</h4>
      <p>No connection between domain and company</p>
      <pre><code>Company: "Acme Corp"
Email: john@randomcompany.com
→ No connection → Score: 0.0</code></pre>

      <!-- API Reference -->
      <h2 id="api-reference">🔌 API Reference</h2>

      <h3>IPinfo API Endpoints</h3>

      <h4>IP Lookup</h4>
      <pre><code>GET https://ipinfo.io/{ip}?token={token}

Example:
https://ipinfo.io/8.8.8.8?token=YOUR_TOKEN</code></pre>

      <h4>Response Format</h4>
      <pre><code>{
  "ip": "8.8.8.8",
  "hostname": "dns.google",
  "city": "Mountain View",
  "region": "California",
  "country": "US",
  "loc": "37.4056,-122.0775",
  "org": "AS15169 Google LLC",
  "postal": "94043",
  "timezone": "America/Los_Angeles",
  "privacy": {
    "vpn": false,
    "proxy": false,
    "tor": false
  }
}</code></pre>

      <h3>Rate Limits</h3>
      <ul>
        <li><strong>Free:</strong> 50,000 requests/month</li>
        <li><strong>Cloudflare Worker:</strong> 100 requests per 10 minutes per IP</li>
      </ul>

      <!-- Troubleshooting -->
      <h2 id="troubleshooting">🔧 Troubleshooting</h2>

      <h3>Common Issues</h3>

      <h4>"Failed to fetch"</h4>
      <p><strong>Cause:</strong> Network issue or API down</p>
      <p><strong>Fix:</strong></p>
      <ul>
        <li>Check internet connection</li>
        <li>Refresh the page</li>
        <li>Try again in a few minutes</li>
        <li>Check <a href="https://status.ipinfo.io" style="color: #FDB813;">IPinfo status page</a></li>
      </ul>

      <h4>"Rate limit exceeded"</h4>
      <p><strong>Cause:</strong> Too many requests in short time</p>
      <p><strong>Fix:</strong></p>
      <ul>
        <li>Wait 10 minutes before trying again</li>
        <li>Process smaller batches</li>
        <li>Check your IPinfo quota at dashboard</li>
      </ul>

      <h4>"Invalid IP format"</h4>
      <p><strong>Cause:</strong> IP not in xxx.xxx.xxx.xxx format</p>
      <p><strong>Fix:</strong></p>
      <ul>
        <li>Ensure format is correct (e.g., 8.8.8.8)</li>
        <li>Remove spaces or special characters</li>
        <li>One IP per line in manual mode</li>
      </ul>

      <h4>"Private IP blocked"</h4>
      <p><strong>Cause:</strong> Attempting to enrich internal IP (security feature)</p>
      <p><strong>Fix:</strong></p>
      <ul>
        <li>Remove private IPs: 10.x.x.x, 192.168.x.x, 127.x.x.x</li>
        <li>Only public IPs can be enriched</li>
      </ul>

      <h4>Tool not working on corporate network</h4>
      <p><strong>Cause:</strong> Firewall blocking Cloudflare Workers domain</p>
      <p><strong>Fix:</strong></p>
      <ul>
        <li>Try on personal network/hotspot</li>
        <li>Ask IT to whitelist *.workers.dev</li>
        <li>Use VPN (if allowed)</li>
      </ul>

      <!-- Advanced Usage -->
      <h2 id="advanced-usage">🎓 Advanced Usage</h2>

      <h3>CRM Integration</h3>

      <h4>Salesforce</h4>
      <ol>
        <li>Export enriched CSV</li>
        <li>Setup → Data Import Wizard</li>
        <li>Choose Leads or Contacts</li>
        <li>Upload CSV and map fields</li>
        <li>Import</li>
      </ol>

      <h4>HubSpot</h4>
      <ol>
        <li>Export enriched CSV</li>
        <li>Contacts → Import</li>
        <li>Upload file</li>
        <li>Map columns to properties</li>
        <li>Import</li>
      </ol>

      <h3>Batch Processing Tips</h3>
      <ul>
        <li><strong>Small batches (1-100):</strong> Process immediately</li>
        <li><strong>Medium batches (100-500):</strong> Keep browser tab active</li>
        <li><strong>Large batches (500+):</strong> Split into smaller files, process during low-usage times</li>
      </ul>

      <h3>Custom Scoring Thresholds</h3>
      <p>Adjust acceptance thresholds based on your use case:</p>
      <ul>
        <li><strong>High-volume leads:</strong> Threshold 0.75+</li>
        <li><strong>Enterprise sales:</strong> Threshold 0.8+</li>
        <li><strong>Fraud prevention:</strong> Review all freemail + scores <0.7</li>
      </ul>

      <!-- FAQ -->
      <h2 id="faq">❓ FAQ</h2>

      <h3>Is SolunIP Labs really free?</h3>
      <p>Yes! The tool is 100% free. You only need a free IPinfo API token (50k requests/month included).</p>

      <h3>Do you store my data?</h3>
      <p>Absolutely not. All processing happens in your browser. We never see or store your data. It's privacy-first by design.</p>

      <h3>How accurate is the IP data?</h3>
      <p>City-level accuracy is 99%+ (powered by IPinfo). Country-level is nearly 100% accurate.</p>

      <h3>Can I use this for my business?</h3>
      <p>Yes! Commercial use is allowed. Perfect for marketing operations, sales operations, and fraud prevention.</p>

      <h3>What data fields do I get?</h3>
      <p>Location (city/region/country), coordinates, timezone, company name, ASN, hostname, email validation scores, privacy flags (VPN/proxy/Tor), and more.</p>

      <h3>Do I need technical skills?</h3>
      <p>Nope! If you can upload a CSV and click a button, you're good to go. No coding required.</p>

      <h3>What if I exceed 50k requests/month?</h3>
      <p>You can upgrade your IPinfo plan starting at $30/month for 250k requests. See <a href="https://ipinfo.io/pricing" style="color: #FDB813;">IPinfo pricing</a>.</p>

      <h3>Can I self-host this tool?</h3>
      <p>Yes! The code is open source. Visit our <a href="https://github.com/yourusername/solunip-labs" style="color: #FDB813;">GitHub repository</a> for deployment instructions.</p>

      <!-- Support -->
      <h2 id="support">💬 Support & Contact</h2>

      <h3>Get Help</h3>
      <ul>
        <li><strong>Email:</strong> support@soluniplabs.com</li>
        <li><strong>GitHub Issues:</strong> <a href="https://github.com/yourusername/solunip-labs/issues" style="color: #FDB813;">Report bugs or request features</a></li>
        <li><strong>Documentation:</strong> You're reading it! 📚</li>
      </ul>

      <h3>Response Times</h3>
      <ul>
        <li><strong>Critical issues:</strong> 24 hours</li>
        <li><strong>General support:</strong> 48 hours</li>
        <li><strong>Feature requests:</strong> 1 week (via GitHub)</li>
      </ul>

      <h3>Consulting Services</h3>
      <p>Need help implementing lead validation for your team?</p>
      <ul>
        <li><strong>Lead Validation Audit:</strong> $1,500</li>
        <li><strong>Implementation Package:</strong> $5,000-$10,000</li>
        <li><strong>Fractional Marketing Ops:</strong> $4,000-$8,000/month</li>
      </ul>
      <p><a href="mailto:consulting@soluniplabs.com" style="color: #FDB813;">Email us</a> to learn more.</p>

      <h3>Community</h3>
      <ul>
        <li><strong>Twitter:</strong> <a href="https://twitter.com/soluniplabs" style="color: #FDB813;">@soluniplabs</a></li>
        <li><strong>LinkedIn:</strong> <a href="https://linkedin.com/company/solunip-labs" style="color: #FDB813;">SolunIP Labs</a></li>
        <li><strong>GitHub:</strong> <a href="https://github.com/yourusername/solunip-labs" style="color: #FDB813;">solunip-labs</a></li>
      </ul>

      <div class="callout">
        <strong>🌟 Enjoying SolunIP Labs?</strong>
        <p>Star us on <a href="https://github.com/yourusername/solunip-labs" style="color: #FDB813;">GitHub</a>, share with colleagues, or write a testimonial. Every bit of support helps!</p>
      </div>

      <hr style="border: none; border-top: 1px solid rgba(253, 184, 19, 0.2); margin: 60px 0 40px;">
      
      <p style="text-align: center; color: #95A5A6;">
        <strong>Built with ☀️ and 🌙 by the SolunIP Labs team</strong><br>
        <a href="/" style="color: #FDB813;">soluniplabs.com</a> • 
        <a href="/app" style="color: #FDB813;">Launch Tool</a> • 
        <a href="https://github.com/yourusername/solunip-labs" style="color: #FDB813;">GitHub</a>
      </p>
    </main>
  </div>

  <!-- Footer -->
  <footer>
    <p>© 2025 SolunIP Labs • Illuminating the unseen web ☀️🌙</p>
    <p style="margin-top: 10px;">
      <a href="/" style="color: #95A5A6;">Home</a> • 
      <a href="/app" style="color: #95A5A6;">Launch Tool</a> • 
      <a href="/docs" style="color: #95A5A6;">Documentation</a> • 
      <a href="/privacy" style="color: #95A5A6;">Privacy</a> • 
      <a href="/terms" style="color: #95A5A6;">Terms</a>
    </p>
  </footer>
</body>
</html>
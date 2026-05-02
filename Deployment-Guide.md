<html><head></head><body><h1>AWS Deployment Guide — AWS Cloud Club Website</h1><p>A practical guide for deploying the website to AWS using <strong>S3 + CloudFront</strong>.<br>Follow this step-by-step — no prior AWS experience required.</p><hr><h2>🚀 Getting Started</h2><p>Before deploying, make sure your project builds correctly:</p><pre><code class="language-bash">npm install       # install dependencies
npm run build     # create production build
</code></pre><p>For static export (Next.js only), ensure:</p><pre><code class="language-js">// next.config.js
module.exports = {
  output: "export",
};
</code></pre><p>After building, your output folder will be:</p><pre><code>out/
</code></pre><hr><h2>🏗️ Architecture Overview</h2><pre><code>User Browser
   │
   ▼
CloudFront (CDN + HTTPS)
   │
   ▼
S3 Bucket (Static Files)
</code></pre><ul><li><p>S3 stores your website files</p></li><li><p>CloudFront serves them globally with HTTPS</p></li><li><p>No backend required</p></li></ul><hr><h2>🪣 Step 1 — Create S3 Bucket</h2><p>Go to <strong>AWS Console → S3 → Create Bucket</strong></p><p>Set:</p><ul><li><p>Bucket name: your domain (e.g. awscloudclubunimelb.com)</p></li><li><p>Region: closest to users (e.g. ap-southeast-2)</p></li><li><p>Block Public Access: ✅ KEEP ENABLED</p></li></ul><p>Click <strong>Create Bucket</strong></p><hr><h2>📤 Step 2 — Upload Website Files</h2><ul><li><p>Open your S3 bucket</p></li><li><p>Go to <strong>Objects → Upload</strong></p></li><li><p>Upload everything inside:</p></li></ul><pre><code>out/
</code></pre><p>⚠️ Do NOT upload the folder itself — upload its contents.</p><hr><h2>🌍 Step 3 — Create CloudFront Distribution</h2><p>Go to <strong>CloudFront → Create Distribution</strong></p><h3>Origin Settings</h3><ul><li><p>Origin domain → select your S3 bucket</p></li><li><p>Origin access → Create new OAC</p></li><li><p>Enable:</p><ul><li><p>✅ Sign requests</p></li><li><p>✅ Update bucket policy automatically</p></li></ul></li></ul><h3>Default Cache Behavior</h3><ul><li><p>Viewer protocol policy → Redirect HTTP to HTTPS</p></li><li><p>Allowed methods → GET, HEAD</p></li></ul><h3>Default Root Object</h3><pre><code>index.html
</code></pre><hr><h2>🔒 Step 4 — Add HTTPS (SSL Certificate)</h2><p>Go to <strong>AWS Certificate Manager (ACM)</strong></p><ul><li><p>Click <strong>Request certificate</strong></p></li><li><p>Choose → Public certificate</p></li></ul><p>Add domains:</p><pre><code>yourdomain.com
www.yourdomain.com
</code></pre><ul><li><p>Choose DNS validation (recommended)</p></li></ul><hr><h2>🌐 Step 5 — Connect Domain (Route 53)</h2><p>Go to <strong>Route 53 → Hosted Zones</strong></p><h3>Create Hosted Zone</h3><ul><li><p>Enter your domain name</p></li></ul><h3>Add Records</h3><h4>Root Domain</h4><ul><li><p>Type: A</p></li><li><p>Alias: ✅ Yes</p></li><li><p>Target: CloudFront distribution</p></li></ul><h4>WWW Subdomain</h4><ul><li><p>Type: CNAME</p></li><li><p>Name: www</p></li><li><p>Value: your root domain</p></li></ul><hr><h2>🔁 Step 6 — Attach Domain to CloudFront</h2><p>In your CloudFront distribution:</p><ul><li><p>Add Alternate Domain Names (CNAMEs):</p></li></ul><pre><code>yourdomain.com
www.yourdomain.com
</code></pre><ul><li><p>Attach SSL certificate from ACM</p></li></ul><hr><h2>⚡ Step 7 — Invalidate Cache</h2><p>After deployment:</p><p>Go to <strong>CloudFront → Invalidations → Create</strong></p><pre><code>/*
</code></pre><p>This ensures new changes appear immediately.</p><hr><h2>🔐 Step 8 — Add Security Headers (Recommended)</h2><p>In <strong>CloudFront → Response Headers Policy</strong>, add:</p><pre><code>Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
</code></pre><hr><h2>📈 Deployment Workflow</h2><h3>Manual Deployment</h3><pre><code class="language-bash">npm run build
</code></pre><p>Then:</p><ul><li><p>Upload <code inline="">/out</code> to S3</p></li><li><p>Invalidate CloudFront cache</p></li></ul><hr><h3>Recommended Workflow (Simple)</h3><p>Every time you update the site:</p><ol><li><p>Make changes</p></li><li><p>Run:</p></li></ol><pre><code class="language-bash">npm run build
</code></pre><ol start="3"><li><p>Upload new files to S3</p></li><li><p>Invalidate cache</p></li></ol><hr><h2>✅ What You SHOULD Do</h2><ul><li><p>Always run <code inline="">npm run build</code> before deploying</p></li><li><p>Always invalidate CloudFront after updates</p></li><li><p>Keep S3 bucket private (use OAC only)</p></li><li><p>Use HTTPS (CloudFront + ACM)</p></li></ul><hr><h2>❌ What You SHOULD NOT Do</h2>
Action | Why
-- | --
Making S3 bucket public | Security risk
Editing CloudFront defaults randomly | Can break routing
Skipping cache invalidation | Old site will show
Uploading wrong folder (not /out) | Site will break

<hr></body></html>
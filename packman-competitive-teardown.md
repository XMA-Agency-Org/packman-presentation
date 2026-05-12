---
theme: default
colorSchema: light
layout: cover
class: text-center
title: Packman — Funnel Audit
info: XMA Agency Presentation
fonts:
  sans: Inter
  weights: '400,700,900'
---

# Packman
## <span class="accent">Funnel Audit</span>

<p class="cover-meta">XMA Agency · May 2026</p>

---
layout: center
---

## Agenda

<div style="margin-top: 1.5rem; display: flex; flex-direction: column; gap: 0.75rem; font-size: 1.2rem; color: var(--pm-text);">
  <div><span style="color: var(--pm-muted); font-size: 0.9rem; margin-right: 0.75rem;">Section 1</span> The Landing Page</div>
  <div><span style="color: var(--pm-muted); font-size: 0.9rem; margin-right: 0.75rem;">Section 2</span> The Signup Flow</div>
  <div><span style="color: var(--pm-danger); font-size: 0.9rem; margin-right: 0.75rem;">Section 3</span> <span style="color: var(--pm-danger);">Security</span></div>
</div>

---
layout: center
class: text-center
---

# <span class="accent">Theory of Constraints</span>

<p>One bottleneck controls the output of the entire system.</p>

---
layout: image
image: ./assets/funnel-bottleneck-1.jpg
---

---
layout: section
---

# Section 1
## <span class="accent">The Landing Page</span>

---
layout: center
class: text-center
---

# What a landing page must do

<p style="font-size: 1.3rem; margin-top: 1rem;">
  Build credibility &nbsp;·&nbsp; Build trust &nbsp;·&nbsp; Show the solutions &nbsp;·&nbsp; Target ICP
</p>

---
layout: default
class: p-0
---

<div style="position:absolute;inset:0;overflow:hidden;">
  <iframe
    src="https://zid.sa/en"
    style="width:156%;height:156%;transform:scale(0.64);transform-origin:top left;border:none;"
  />
</div>

---
layout: default
class: p-0
---

<div style="position:absolute;inset:0;overflow:hidden;">
  <iframe
    src="https://packman.ai"
    style="width:156%;height:156%;transform:scale(0.64);transform-origin:top left;border:none;"
  />
</div>

---
layout: section
---

# Section 2
## <span class="accent">The Signup Flow</span>

---
layout: default
class: p-0
---

<SignupFlowCurrent />

---
layout: center
class: text-center
---

# Zid: Register first.

<p>Email → product category → done. Onboarding happens inside the product.</p>

---
layout: center
class: text-center
---

# Salla: Register first.

<p>Same logic. Same result: more signups, more retargeting surface.</p>

---
layout: center
class: text-center
---

# The pattern: collect email first, onboard later.

---
layout: center
class: text-center
---

# Why this wins

<p style="font-size: 1.3rem; line-height: 2.2;">
  Email captured &nbsp;→&nbsp; retargeting unlocked<br>
  Drop-off recovered &nbsp;→&nbsp; marketing automation possible<br>
  Signup count up &nbsp;→&nbsp; pipeline grows
</p>

---
layout: image
image: ./assets/signup-flow-proposed.jpg
---

---
layout: section
---

# Section 3
## <span class="accent">Security</span>

---
layout: center
class: text-center
---

# We found a vulnerability.

---
layout: center
class: text-center
---

# IDOR

<p>Insecure Direct Object Reference — one of OWASP's top 10.</p>

---
layout: center
---

## The endpoints

<div style="margin-top: 1.5rem; display: flex; flex-direction: column; gap: 1rem;">
  <span class="code-path">GET https://api.packman.ai/ae/customers/:id</span>
  <span class="code-path">GET https://api.packman.ai/ae/sellers/:id</span>
</div>

<p style="margin-top: 1.5rem;">Sequential integer IDs. No authorization scoping.</p>

---
layout: center
class: text-center
---

# Any authenticated seller token can read any record.

<p class="danger">Seller 1 can query customer 500. Or seller 80.</p>

---
layout: default
---

<SellerTable />

---
layout: default
---

<CustomerTable />

---
layout: center
class: text-center
---

# This is a UAE data protection violation.

<p>Personal data of customers and sellers, accessible to any user with a token.</p>

---
layout: center
class: text-center
---

# The fix

<p style="font-size: 1.3rem; line-height: 2.2;">
  Replace integer IDs with UUIDs &nbsp;·&nbsp; Scope auth to the requesting user<br>
  Add rate limiting &nbsp;·&nbsp; Add an audit log
</p>




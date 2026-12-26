FIFOX PRODUCT UPDATE — December 25, 2026

Purpose: Integrate the developments below into the existing FIFOX model and return (a) thesis fit, (b) recommended build order, (c) walk-in demonstration script for a high-volume pub/restaurant target, and (d) risks or gaps, stated briefly after the recommendations.

Product definition: FIFOX is an AI restaurant-operations platform created by Winner King. Architecture: on-site local language models (Ollama) with Toast extensions configured as a coordinated pipeline. FIFOX is not SaaS and does not use VAPI. The restaurant owns its agents and data. Design goal: zero ongoing AI usage cost. Positioning: restaurant computer performance tuning. Go-to-market wedge: Toast Advocates referrals, inbound first, focused on new restaurants equipping point-of-sale from inception. Workflow automation: n8n conveyor belt.

1. Website-first, pre-built demonstration
Build a working demonstration website for the target restaurant before the meeting. The owner reviews his own restaurant presented with image-led design, clear navigation, online ordering, and payment flow comparable to major chains, then identifies desired changes. Discovery rule: the owner names operational bottlenecks first; FIFOX recommends only the modules that address those bottlenecks.

2. Target profile
Prioritize high-volume restaurants whose online and to-go sales underperform in-house sales. This gap commonly indicates limited delivery-app integration and a static website. Proposed remedy: upgraded website, Toast online ordering routed to kitchen printers, and Lunchbox integration for delivery platforms, subject to each platform's authorization requirements.

3. Essential control: Set Your Pickup Timer
Website orders route to the kitchen and simultaneously start a customer-facing pickup countdown. Owner/manager sets quoted pickup time by daypart (example: 35 minutes during 5-8 PM peak, automatically returning to 25 minutes off-peak). Menu-item preparation classes apply underneath (example: pizza 26-27 minutes, burger 15 minutes or less, chicken tenders 12-15 minutes); the longest item determines the quote, with modest padding so orders typically complete before the countdown ends. A temporary rush adjustment may extend quotes before payment and then auto-revert. Kitchen completion triggers a ready notification. Nightly reporting shows orders completed within or beyond quote by hour.

Professional standards for all output: consistent FIFOX naming; no slang; no invented prices, credentials, integrations, or client results; distinguish demonstrated features from planned features; state third-party authorization dependencies (Toast, Lunchbox, payment processing); include accessibility, mobile performance, data ownership, security, testing, and support considerations where relevant; one concrete build step at a time.

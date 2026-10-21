# Overview
This document describes the workflow used to identify, assign, and notify Lead Volunteers for newly created Help Requests.

The process supports multiple scenarios, including:
* Creator-designated Lead Volunteers
* Automatic Lead Volunteer discovery
* Natural calamity requests
* Remote and In-Person requests
* Category-based volunteer matching
* Beneficiary profile-based filtering
* Lead Volunteer notification

<html>
<body>
<!--StartFragment--><html contenteditable="false"><head><style>
a {
    text-decoration: none;
    color: #464feb;
}
tr th, tr td {
    border: 1px solid #e6e6e6;
}
tr th {
    background-color: #f5f5f5;
}
</style></head><tbody contenteditable="false"><tr><td style="vertical-align:top"><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><h2>1. Creator-Assigned Lead Volunteer</h2>
<div class="paragraph-in-scc-markdown-text ___1ngh792 ftgm304 f1iaxwol">During Help Request creation, a volunteer user may indicate that they are willing to serve as the Lead Volunteer for the request.</div>
<h3>UI Behavior</h3>
<div class="paragraph-in-scc-markdown-text ___1ngh792 ftgm304 f1iaxwol">The <strong>"Can you be the Lead Volunteer?"</strong> field is displayed differently based on the user's role:</div>
<div class="___5wvz9a0 ftgm304 f1oy3dpc fm6nont f48hbct" role="presentation" data-stable-ignore="true" tabindex="0" data-tabster="{&quot;restorer&quot;:{&quot;type&quot;:1}}" aria-expanded="false">
















<div class="___1dmoc29 f10pi13n ftgm304 f1enuhaj fdclmfp f1nbblvp fat0sn4 f1ov4xf1 fekwl8i f1lmfglv f1oz7aqm f1abmfm4 f1w619qj f16h0jq8">
User Type | Available Options
-- | --
Volunteer | Yes / No
Non-Volunteer | No Only

</div></div>
<h3>Processing Logic</h3>
<div class="paragraph-in-scc-markdown-text ___1ngh792 ftgm304 f1iaxwol">If the creator selects <strong>Yes</strong>:</div>
<ol>
<li class="___ccc16d0 fje8fi8 f1ng9h0j f1bwykku f18jd3zf">The creator is automatically assigned as the Lead Volunteer.</li>
<li class="___ccc16d0 fje8fi8 f1ng9h0j f1bwykku f18jd3zf">No volunteer search is performed.</li>
<li class="___ccc16d0 fje8fi8 f1ng9h0j f1bwykku f18jd3zf">No notification workflow is initiated for lead volunteer discovery.</li>
</ol>
<div class="paragraph-in-scc-markdown-text ___1ngh792 ftgm304 f1iaxwol">This represents the shortest execution path in the process.</div>
</div></td></tr><tr></tr></tbody></html><!--EndFragment-->
</body>
</html>
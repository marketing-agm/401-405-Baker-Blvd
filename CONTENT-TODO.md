# 401 & 405 Baker Blvd: content status

Draft started 2026-11-20 from the Seneca proposal. Every open item below shows in the page as an amber
`[bracketed]` chip or a dashed "To complete" box.

## Outstanding

| Item | Where | Who |
|---|---|---|
| Draft management agreement PDF (one per LLC, same terms) and link on the button | Slide 09, Ready to Proceed | Makenzie |
| Signature title under Courtney Severson (currently "AGM Real Estate Group") | Cover | Courtney |
| Build the PDF and enable the Download PDF button | Cover | After the above |

## Changes of 2026-11-30
- Team: Alix Vanwagoner is the Property Manager. Cindy Miller removed throughout. Steve added as
  Building Engineer and Justin as Director of Construction and Facilities.
- Fees: 5% of gross rents at both properties, $1,000 monthly minimum at 401 and $1,500 at 405,
  one-time $2,000 onboarding fee with a footnote on out-of-scope forensic accounting. Building
  engineer shows "Hourly Rate".
- First 90 Days, Day 11-30: now "Lease Review & Inspection", with the initial property condition
  inspection.
- Next Steps: "Walk the buildings" removed. Step 01 is signing the agreements.

## Changes of 2026-11-30 (second round)
- Cover letter replaced with Leary's text, addressed to Tad and Craig, signed by Courtney Severson.
- Property: tenant placeholder removed; "In the first 30 days" and the Two Entities opening reworded.
- Photos: 401 and 405 replaced with better assessor frontages, cropped and enhanced (still 400 x 300
  sources, upscaled). Aerials re-exported at higher resolution and colour-corrected. Real photography
  would still be an improvement.

## Changes of 2026-11-30 (third round)
- Steven Burgess (Building Engineer, 206.843.5292, sburgess@agm.construction) and Justin Totten
  (Director of Construction and Facilities, 206.843.5280, jtotten@agm.construction) filled in.
  Their numbers are labelled "Phone" on the contact page.
- List markers in the 90-day plan changed from dashes to round bullets.

## Assumptions to confirm
- **Onboarding fee.** Shown as a single one-time $2,000, not per property. Confirm whether it is $2,000
  in total or $2,000 for each LLC.
- **Both buildings are leased on NNN terms.** Taken from the email's request to review NNN charges.
  Neither building appears in current Tukwila for-lease listings; both had marketing listings in 2024
  and tenant-improvement permits in 2024-25.
- **The preventative maintenance schedule** (slide 04) is a proposed schedule from the assessor data
  (hot-water radiant heat at 401, space heaters at 405, both sprinklered, low-slope roofs visible in the
  2025 aerial). It is set after the engineer's first walk.
- **Track Record** (Pacific Business Park case study, Mount Si, Clover) is unchanged from Seneca.

## Release check
- `grep -c 'class="tbd' index.html` returns 0
- Rebuild the PDF and enable the cover button
- No em dashes: `python3 -c "print(open('index.html',encoding='utf-8').read().count(chr(0x2014)))"`

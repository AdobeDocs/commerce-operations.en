# About Adobe Commerce security patch releases

**Security Bug Fix**: A software code change that resolves an identified security issue and delivers expected results in an affected product area. These fixes are generally backward compatible.

**Security Enhancement**: A software improvement or configuration change to improve security proactively within the application. These security enhancements help address security risks that impact the security posture of the Adobe Commerce application but may be backward incompatible.

With security patch releases, you can keep your site more secure without applying additional quality fixes and enhancements that are contained within a full patch release. Security patch releases are appended with '-pN', where N is the incremental patch version beginning with 1 (for example, 2.3.5-p1). Security patch releases can also include hotfixes required to address critical issues that affect the Adobe Commerce application.

Security patch releases can also include compliance-related changes that are required to ensure that the Adobe Commerce application can meet compliance requirements. These changes may introduce backward-incompatible changes and are required to ensure that all supported release lines remain compliant.

Each security patch release is based on the prior full patch release. It contains quality and security fixes from prior patch release and security fixes created between the prior full patch release and the security patch release.

{{$include /help/_includes/release-notes/extended-support-policy-note.md}}

## Isolated critical security fixes

Beginning in January 2027, release lines in standard or extended support receive a new category of monthly, targeted, non-cumulative isolated critical security fixes for Critical vulnerabilities with a Common Vulnerability Scoring System (CVSS) score from 9.0 to 10.0, inclusive, alongside monthly cumulative Composer `-pN` releases. The same critical fixes are included in the corresponding cumulative release. The isolated critical fixes apply only to the immediately preceding `-p` release for the same release line, enabling rapid remediation when customers cannot immediately apply the new full Composer security patch release. They do not replace the complete set of fixes in cumulative releases.

This category is separate from the existing isolated security patch file program, which is discontinued for standard and extended support. See the [security patching policy](/help/release/security-patching-policy.md#monthly-isolated-critical-security-fixes) for eligibility and application instructions.

## Isolated security patch file

Isolated security patch files are non-cumulative, standalone patch files that include fixes for one or more security vulnerabilities only, without any additional feature updates or non-security changes. Beginning in January 2027, this existing category is available only for Adobe Commerce 2.4.4, 2.4.5, and 2.4.6 during their [security-only transitional period](/help/release/lifecycle-policy.md#security-only-transitional-period), when no new `-pN` releases are provided.

Transitional files are tested exclusively against the latest `-p` release for the applicable release line; customers must upgrade to that baseline before applying them. Details about the vulnerabilities are provided in the associated security bulletin, which links to a Knowledge Base (KB) article with instructions for applying the patch and additional information. See the [transitional patch policy](/help/release/security-patching-policy.md#isolated-security-patches-during-the-security-only-transitional-period) for eligibility and application instructions.

See [Adobe Security Bulletins and Advisories](https://www.adobe.com/trust/security/bulletins-and-advisories.html) to find the latest security updates available for Adobe Commerce.

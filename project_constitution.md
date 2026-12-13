# ACK Kathera Church — Project Constitution

**Project status:** Proposal / Prototype  
**Project name:** ACK Kathera Church  
**Development approach:** AI-assisted, phased development  
**Frontend builder:** Lovable  
**Source control:** GitHub  
**Planned backend:** Supabase

## 1. Project mission

Build a professional, modern, multilingual and secure digital platform for ACK Kathera Church.

The platform should communicate the church's identity, make information accessible to visitors, provide digital access to church activities and eventually allow authorised church administrators to manage website content.

The final product must be maintainable, responsive, accessible, secure and suitable for long-term use.

## 2. Core engineering principles

1. Build in controlled phases.
2. Plan before implementing.
3. Never generate the entire application in one prompt.
4. Never introduce unnecessary complexity.
5. Prefer maintainable, readable and well-structured code.
6. Reuse components where appropriate.
7. Test each major feature before proceeding.
8. Document important architectural decisions.
9. Preserve existing working functionality when making changes.
10. Never claim something works without testing it.

## 3. Truthfulness and church information

The website must never invent:

- Church history.
- Leadership names or biographies.
- Official mission and vision statements.
- Church contact information.
- Official logos or branding.
- Payment details.
- Actual church events or announcements.

Where information is unavailable, use clearly identified placeholders.

The proposed navy blue, white and gold visual identity is provisional and must not be presented as officially approved branding.

Stock and AI-generated images must never be represented as photographs of the actual congregation or church events.

## 4. Design standards

The website should have:

- A premium, elegant and welcoming appearance.
- Consistent typography, spacing and colour usage.
- Responsive desktop, tablet and mobile layouts.
- Clear navigation and accessible interactions.
- Professional photography.
- Smooth, purposeful animations.
- Good performance on lower-end mobile devices.

Animations must respect reduced-motion accessibility preferences.

Avoid excessive visual effects that compromise usability or performance.

## 5. Technology principles

Planned technologies:

- Lovable for AI-assisted development.
- GitHub for source control.
- Supabase for PostgreSQL database, authentication and storage.
- A suitable frontend framework and supporting libraries, subject to architecture review.

Do not introduce a new framework, library or service without explaining why it is needed.

Never expose database credentials, private API keys, service-role keys or other secrets in frontend code or GitHub.

Use environment variables and appropriate server-side operations.

## 6. Security requirements

Security is mandatory, not an optional final feature.

Requirements:

- Enforce authorisation on the server.
- Implement and test Supabase Row Level Security (RLS).
- Apply least-privilege access.
- Validate and sanitise untrusted input.
- Protect authentication and administrative functions.
- Prevent unauthorised access to private information.
- Restrict file uploads by type, size and access policy.
- Protect sensitive API operations.
- Apply appropriate abuse and spam protection.
- Keep secrets out of source control.
- Implement backups and recovery procedures.
- Review dependencies and security advisories.

Never assume that hiding a button or page makes an operation secure.

Never claim the application is completely secure or vulnerability-free.

## 7. Administrator permissions

The planned administrative roles are:

- Super Admin: full administrative access.
- Events Admin: events and announcements.
- Media Admin: sermons and gallery.
- Ministry Admin: assigned ministry content.
- Finance Admin: approved giving information.

Permissions must be enforced by the backend.

No real administrator accounts should be created before church authorisation.

## 8. Privacy and sensitive information

Prayer requests may contain sensitive personal information.

Do not activate prayer-request collection until the church approves the feature, its privacy policy, retention arrangements and access controls.

Do not expose private submissions publicly.

Collect only information necessary for a clearly defined purpose.

## 9. Payments and giving

M-Pesa giving information must remain inactive or clearly marked as a placeholder until the church provides and approves official payment details.

Never invent a Paybill number, Till number or transaction information.

Actual payment processing must only be implemented after formal authorisation and security review.

## 10. Multilingual support

Planned languages:

- English
- Kiswahili
- Kikuyu
- Kiembu

English is the default language.

Translations must be reviewed by competent speakers before publication. AI-generated translations must not automatically be treated as authoritative.

## 11. Quality assurance

Before production release, test:

- Mobile responsiveness.
- Desktop and tablet layouts.
- Navigation and links.
- Forms and validation.
- Authentication and permissions.
- Database access policies.
- File upload restrictions.
- Accessibility.
- Search engine optimisation.
- Loading performance.
- Browser compatibility.
- Backup and recovery procedures.

## 12. Development discipline

For every development phase:

1. Explain the objective.
2. Identify dependencies.
3. Plan the implementation.
4. Obtain approval before major architectural changes.
5. Implement a manageable scope.
6. Inspect the generated code.
7. Test the functionality.
8. Review security implications.
9. Commit working changes to GitHub.
10. Update the task plan.

AI-generated code must be treated as code requiring review, not automatically trusted code.

## 13. Project ownership and authorisation

This project is currently a proposal.

Do not present the website as officially commissioned or approved by ACK Kathera Church.

Before production launch, obtain appropriate church approval and arrange for the church to own its domain, production accounts and administrative credentials.

The church should retain control of its digital assets.

---

**Final rule:** Professional appearance is not enough. Every feature must be truthful, usable, maintainable, tested and appropriately secured.

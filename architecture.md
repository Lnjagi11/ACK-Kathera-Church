# ACK Kathera Church — System Architecture

**Document status:** Initial proposal — pending technical review  
**Project stage:** Architecture planning

## 1. Architecture objectives

The application must be:

- Maintainable and scalable.
- Secure by design.
- Responsive across devices.
- Accessible.
- Easy for authorised church administrators to manage.
- Suitable for future feature expansion.
- Structured to avoid unnecessary complexity.

## 2. Proposed system components

The system will consist of the following components:

### A. Public frontend

Responsible for displaying the church website to visitors.

Planned sections:

- Home
- About
- Ministries
- Events
- Sermons
- Gallery
- Giving
- Contact

Additional functionality:

- Multilingual interface.
- Responsive navigation.
- Visitor information.
- Search-engine-friendly pages.

### B. Administration frontend

A protected dashboard for authorised administrators.

Planned modules:

- Dashboard overview.
- Content management.
- Event management.
- Sermon management.
- Gallery management.
- Ministry management.
- User and role management.
- Approved giving information management.

### C. Backend

Supabase is the proposed backend platform.

Expected services:

- PostgreSQL database.
- Authentication.
- File storage.
- Row Level Security.
- Server-side operations where required.

The final implementation must be reviewed before backend configuration.

### D. External services

Potential integrations:

- Google Maps.
- M-Pesa.
- Email delivery service.
- Newsletter service.
- Video hosting platforms.

These integrations must only be implemented when their requirements and authorisation are established.

## 3. Proposed application routes

Public routes:

- `/`
- `/about`
- `/ministries`
- `/events`
- `/sermons`
- `/gallery`
- `/giving`
- `/contact`

Administrative routes:

- `/admin`
- `/admin/events`
- `/admin/sermons`
- `/admin/gallery`
- `/admin/ministries`
- `/admin/users`
- `/admin/settings`

All administrative routes must enforce authentication and authorisation.

Protecting routes in the frontend alone is insufficient. Backend permissions must independently enforce access restrictions.

## 4. Proposed content domains

The application should organise content into distinct domains:

- Church information.
- Ministries.
- Events and announcements.
- Sermons and teachings.
- Gallery media.
- Contact submissions.
- Newsletter subscriptions.
- Giving information.
- Prayer requests, subject to approval.
- Administrative users and permissions.

Detailed database tables and relationships will be documented separately in `database_schema.md`.

## 5. Authentication and authorisation

Supabase Authentication is proposed for administrator accounts.

The application will use role-based access control.

Proposed roles:

- Super Admin.
- Events Admin.
- Media Admin.
- Ministry Admin.
- Finance Admin.

Permissions must be enforced at the database and server levels.

No production administrator accounts should be created before church approval.

## 6. Data protection

The architecture must distinguish between:

- Public website content.
- Authenticated administrative information.
- Private user submissions.
- Sensitive financial or personal information.

Public visitors must never gain access to private administrative records.

Sensitive submissions must not be publicly readable.

## 7. Frontend engineering standards

The frontend should use:

- Reusable components.
- Consistent design tokens.
- Clear component responsibilities.
- Centralised routing.
- Structured content management.
- Appropriate loading and error states.
- Responsive layouts.
- Accessible interactions.

Avoid unnecessary dependencies and duplicated code.

## 8. Performance and accessibility

The architecture must support:

- Optimised images.
- Lazy loading where appropriate.
- Efficient page rendering.
- Reduced-motion preferences.
- Keyboard navigation.
- Accessible colour contrast.
- Semantic HTML.
- Mobile-friendly interactions.

## 9. Security architecture

Security controls must include:

- Backend-enforced permissions.
- Database Row Level Security.
- Input validation.
- Secure authentication.
- Secure file storage.
- Protected server-side operations.
- Environment-based secrets management.
- Appropriate abuse protection.
- Security logging and monitoring.

All security controls must be tested before production deployment.

## 10. Architecture decisions still pending

The following must be verified before implementation:

- Actual frontend framework and version.
- Existing project directory structure.
- Routing implementation.
- Styling system.
- Component library.
- Authentication approach.
- Database schema.
- Storage policies.
- Server-side integration approach.
- Deployment configuration.

Do not assume these decisions have already been made.

## 11. Architecture approval

This document is a proposed architecture, not an approved final implementation.

Any significant architectural changes must be explained, reviewed and documented before implementation.

**Final objective:** A clean, understandable, maintainable and secure system that can be operated by authorised church administrators over the long term.
## 12. Approved development strategy

The project will follow a phased frontend-first development strategy.

### Phase A — Public frontend

Build and validate the public-facing website before implementing backend functionality.

Scope:
- Homepage and public pages.
- Navigation and responsive layouts.
- Design system and reusable components.
- Animations and visual interactions.
- Multilingual frontend structure.
- Placeholder content where official information is unavailable.

The initial frontend must not contain fake authentication, simulated payment processing or misleading functional forms.

### Phase B — Backend

After the public frontend structure is reviewed and approved, integrate Supabase.

Scope:
- PostgreSQL database.
- Authentication.
- Storage.
- Row Level Security.
- Secure server-side operations.

### Phase C — Administration dashboard

Implement the protected dashboard and role-based content management.

### Phase D — Interactive functionality

Implement approved forms, events, sermons, giving information and integrations.

### Phase E — Security and production readiness

Conduct security assessments, accessibility checks, performance testing, deployment verification and final handover.

### Architecture decision

Supabase remains the selected backend.

Cloudflare Workers is a potential deployment target, subject to compatibility testing with the selected TanStack Start configuration.

The public frontend must remain maintainable and must not require a complete rewrite when the backend is introduced.

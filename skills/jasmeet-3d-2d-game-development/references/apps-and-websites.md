# Apps and Websites Playbook

## Requirements

Identify users, platform, main workflows, data stored, integrations, accessibility needs, and launch constraints. Build the smallest complete user journey first.

## Architecture

Separate responsibilities where useful:
- Presentation/UI.
- Application/business logic.
- API or backend.
- Data storage.
- Authentication and authorization.
- Configuration and deployment.

Choose frameworks and databases based on the project requirements, team familiarity, hosting environment, and maintenance cost.

## User experience

- Provide clear navigation and page hierarchy.
- Design responsive layouts for supported screen sizes.
- Include loading, empty, success, and error states.
- Use readable typography and accessible contrast.
- Make forms understandable and validate input.
- Support keyboard navigation where applicable.
- Avoid relying on color alone to communicate status.

## APIs and data

- Define request/response contracts.
- Validate data on the server, not only in the browser.
- Handle timeouts, retries, rate limits, and partial failures.
- Use pagination for large collections.
- Protect user data and restrict access by role.
- Do not put private API keys in browser-delivered code.

## Android-specific checks

- Confirm minimum and target SDK requirements.
- Handle permissions only when needed.
- Test navigation, lifecycle, network loss, and different screen sizes.
- Prepare app signing and release configuration securely.
- Verify store listing assets and policies before publishing.

## Website-specific checks

- Use semantic HTML and meaningful page titles.
- Keep pages usable on mobile and desktop.
- Add metadata and sitemap/robots files where appropriate.
- Do not promise search ranking or indexing; those depend on external search systems.
- Configure HTTPS and appropriate security headers when supported.
- Test supported browsers.

## Verification checklist

- [ ] Main user journey works end to end.
- [ ] Forms validate and show useful errors.
- [ ] Authentication and permissions are enforced.
- [ ] API failures are handled.
- [ ] Responsive and accessibility checks are performed.
- [ ] Secrets are not exposed in client code.
- [ ] Build and deployment steps are documented.

# Contributing to Domain Monitor

We welcome improvements to [Hosteroid’s official Domain Monitor repository](https://github.com/Hosteroid/domain-monitor). Castlegem SRL, trading as Hosteroid, maintains the project. Read the [license](LICENSE) before submitting code, documentation, translations or artwork.

## 🌟 Ways to Contribute

- 🐛 **Report bugs** - Help us identify and fix issues
- 💡 **Suggest features** - Share ideas for improvements
- 📝 **Improve documentation** - Help others understand the project
- 🔧 **Submit code** - Fix bugs or implement features
- 🎨 **Enhance UI/UX** - Improve the user experience
- 🌍 **Add translations** - Make the project accessible to more users

## 🐛 Reporting Bugs

Before submitting a bug report:

1. **Check existing issues** to avoid duplicates
2. **Update to the latest version** to see if the issue persists
3. **Gather information** about your environment

When reporting a bug, include:

- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, PHP version, etc.)
- Error messages and logs
- Screenshots if applicable

Keep credentials, personal details, private domain data and restricted source out of public issues. Send sensitive reports privately to [support@hosteroid.uk](mailto:support@hosteroid.uk).

Use our [Bug Report Template](.github/ISSUE_TEMPLATE/bug_report.md).

## 💡 Suggesting Features

We welcome feature suggestions! Before submitting:

1. **Check the roadmap** to see if it's already planned
2. **Search existing issues** to avoid duplicates
3. **Consider the project scope** - does it fit?

When suggesting a feature, include:

- Clear description of the feature
- Problem it solves
- Use cases and benefits
- Implementation ideas (if any)

Use our [Feature Request Template](.github/ISSUE_TEMPLATE/feature_request.md).

## Contribution terms

Under section 9 of the [license](LICENSE), you retain ownership of your original contribution unless you agree otherwise in writing. When you expressly accept the terms and submit your contribution, you grant Castlegem SRL a perpetual, worldwide, irrevocable, royalty-free, non-exclusive, transferable and sublicensable license to use, reproduce, modify, distribute, commercialize and relicense it.

Only submit work you have the right to contribute. Check whether you need your employer’s permission. Identify third-party material, its source and its license. Keep existing author credits and [third-party notices](THIRD_PARTY_NOTICES.txt) intact.

For a patch, include the following statement in your message. For an authorized pull request, use the matching checkbox in the template.

> I have the right to submit this contribution and expressly accept the contribution terms in section 9 of the Domain Monitor Proprietary Software License, version 1.0.

If you need different terms, contact Hosteroid before sending your work. A contribution does not authorize distribution of an independent edition.

## 🔧 Code Contributions

### Getting Started

1. Discuss the proposed change in the [official issue tracker](https://github.com/Hosteroid/domain-monitor/issues) or contact Hosteroid privately.
2. Clone the project and create a local branch.

   ```bash
   git clone https://github.com/Hosteroid/domain-monitor.git
   cd domain-monitor
   git switch -c feature/your-feature-name
   composer install
   ```

3. Copy `env.example.txt` to `.env`, configure a development database and run the web installer on your local site.
4. Keep your changes private until you submit them directly to Hosteroid. Use the private patch process below unless a maintainer has authorized a pull request.

### Coding Standards

We follow PSR-12 coding standards. Key points:

#### PHP Code Style
- Use 4 spaces for indentation (no tabs)
- Follow PSR-12 naming conventions
- Add type hints for parameters and return types
- Use strict typing: `declare(strict_types=1);`

#### File Organization
- Controllers in `app/Controllers/`
- Models in `app/Models/`
- Services in `app/Services/`
- Views in `app/Views/`

#### Naming Conventions
```php
// Classes: PascalCase
class DomainController {}

// Methods: camelCase
public function getDomainInfo() {}

// Variables: camelCase
$domainName = 'example.com';

// Constants: UPPER_SNAKE_CASE
const MAX_DOMAINS = 1000;

// Database tables: snake_case
domains, notification_groups, notification_logs
```

#### Documentation
```php
/**
 * Get domain information via WHOIS lookup
 *
 * @param string $domain The domain name to lookup
 * @return array|null Domain info or null if lookup fails
 */
public function getDomainInfo(string $domain): ?array
{
    // Implementation
}
```

#### Security
- Always use prepared statements for SQL queries
- Sanitize user input with `htmlspecialchars()`
- Validate and type-check all inputs
- Never expose sensitive data in error messages

### Database Changes

If your contribution includes database changes:

1. **Create a new migration file** in `database/migrations/`
   - Name it: `XXX_descriptive_name.sql` (e.g., `014_add_new_feature.sql`)
   - Use sequential numbering (next available number)
   - Include `IF NOT EXISTS` checks where appropriate

2. **Update `app/Controllers/InstallerController.php`**
   - Add your migration to the `$incrementalMigrations` array
   - Add it to the appropriate version upgrade path

3. **Test the migration** using the web updater at `/install/update`

### Frontend Changes

If modifying views:

- Follow the established design patterns
- Use consistent spacing and styling
- Ensure responsive design (mobile-friendly)
- Test in multiple browsers
- Keep the credit in `app/Views/partials/project-credit.twig` visible and linked to the official project. Verify it on desktop and mobile with a custom application name.
- Preserve the original artwork and attribution under sections 5 and 6 of the license.
- Use semantic HTML
- Keep JavaScript minimal and vanilla (no frameworks)

### Testing

Before submitting:

1. **Test your changes** thoroughly
   - Test in different environments
   - Test edge cases
   - Test with different PHP versions (8.1+)

2. **Check for errors**
   - No PHP warnings or notices
   - No console errors (for UI changes)
   - No SQL errors

3. **Verify functionality**
   - Feature works as expected
   - Doesn't break existing functionality
   - Handles errors gracefully

### Commit Messages

Write clear, descriptive commit messages:

```bash
# Good commit messages
git commit -m "Add RDAP support for .uk domains"
git commit -m "Fix notification duplicate issue on cron"
git commit -m "Update UI design for consistency"

# Bad commit messages
git commit -m "fix bug"
git commit -m "changes"
git commit -m "update"
```

**Format:**
- Use present tense ("Add feature" not "Added feature")
- Be specific and descriptive
- Reference issues when applicable: "Fix #123: Domain refresh error"

### Submit changes to Hosteroid

1. Commit only the files needed for your change. Update the documentation and changelog where relevant.
2. From your local feature branch, create a patch series for the commits you want us to review.

   ```bash
   git format-patch --stdout origin/main..HEAD > ../domain-monitor.patch
   ```

3. Review the patch. Remove secrets, environment files, private user data and unrelated changes. Send it to [support@hosteroid.uk](mailto:support@hosteroid.uk) with a summary, any related issue, test results and the acceptance statement above.
4. If a maintainer has authorized a pull request, open it against [Hosteroid/domain-monitor](https://github.com/Hosteroid/domain-monitor) using the [pull request template](.github/pull_request_template.md) and the agreed branch. Confirm the contribution terms and include the same review details.
5. Follow up through the same channel. Keep changes intended for this project separate from any request for distribution rights.

## 📝 Documentation

Help improve our documentation:

- Fix typos and unclear explanations
- Add examples and use cases
- Improve installation instructions
- Create tutorials or guides
- Translate documentation

## 🎨 Design Guidelines

When contributing UI/UX changes:

- **Consistency** - Follow existing design patterns
- **Accessibility** - Ensure usability for all users
- **Responsiveness** - Works on all screen sizes
- **Performance** - Optimize images and assets
- **Simplicity** - Keep it clean and intuitive

## 🌍 Translations

We welcome translations! To add a new language:

1. Create language files in appropriate directories
2. Follow existing translation structure
3. Test thoroughly with the interface
4. Ensure all strings are translated

## 📜 Code of Conduct

### Our Standards

- Be respectful and inclusive
- Welcome newcomers
- Accept constructive criticism
- Focus on what's best for the community
- Show empathy towards others

### Unacceptable Behavior

- Harassment or discrimination
- Trolling or insulting comments
- Public or private harassment
- Publishing others' private information
- Other unprofessional conduct

## 🏆 Recognition

Significant contributions are acknowledged in the changelog or project history. Tell us how you would like to be credited when you send a private patch.

## 📞 Getting Help

- 💬 [GitHub Discussions](https://github.com/Hosteroid/domain-monitor/discussions) - Ask questions
- 🐛 [Issues](https://github.com/Hosteroid/domain-monitor/issues) - Report bugs
- 📖 [Wiki](https://github.com/Hosteroid/domain-monitor/wiki) - Documentation

## 📋 Project Priorities

Current focus areas:

1. Bug fixes and stability
2. Performance improvements
3. Documentation
4. New notification channels
5. API development
6. Multi-user support

See [CHANGELOG.md](CHANGELOG.md) for the full roadmap.

---

<div align="center">

**Thank you for contributing to Domain Monitor!** 🚀

A project by [Hosteroid](https://www.hosteroid.uk) - Premium Hosting Solutions

</div>


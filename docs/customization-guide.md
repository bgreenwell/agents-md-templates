# Template Customization Guide

## Quick Start

1. Copy template to your project root as `AGENTS.md`
2. Replace `[placeholders]` with your project details
3. Remove sections that don't apply
4. Add project-specific instructions

## Placeholders to Replace

- `[Project Name]` - Your project name
- `[Brief one-line description]` - Project description
- `[key packages]` / `[key crates]` - Main dependencies
- `[Add project-specific conventions]` - Your coding rules

## Common Additions

### Environment Variables
```bash
# Setup
export API_KEY=your_key
export DATABASE_URL=postgres://...
```

### Database Migrations
```bash
# Run migrations
[language-specific command]
```

### Deployment
```bash
# Deploy to production
[deployment commands]
```

## Tips

- Keep it under 200 lines
- Focus on commands agents will use
- Test all commands work
- Update when workflows change

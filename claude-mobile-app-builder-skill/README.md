# Claude Mobile App Builder Skill

> Transform any input into production-ready mobile app deliverables — interactive prototypes, design specs, PRDs, and Claude Code handoff packages.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Skills](https://img.shields.io/badge/Claude-Skills-5A67D8)](https://docs.anthropic.com/claude/docs)

## Overview

This Claude skill acts as a **senior Product Design Manager**, taking any input—napkin sketches, existing codebases, PDF concepts, competitor screenshots, or just an idea—and producing world-class mobile app deliverables that development teams can build from immediately.

### What It Does

- 📱 **Converts web apps to native mobile** (React → SwiftUI/React Native/Flutter)
- 🎨 **Creates interactive HTML prototypes** that work in any browser
- 📋 **Generates complete PRDs** with user flows, screens, and implementation details
- 🎯 **Produces design specifications** with typography, colors, components, and animations
- 💾 **Creates realistic mock data** in JSON format for immediate development
- 🚀 **Provides Claude Code handoff packages** with exact prompts and file structures

## Key Features

### Multi-Input Support
- Existing web app codebases (React, Vue, Angular, Next.js)
- Existing mobile app codebases
- Concept documents (PDF, Markdown, Word)
- Wireframes and mockups
- API specifications
- Brand guidelines
- Just an idea

### Comprehensive Output
- **Interactive Prototype**: Standalone HTML file with working navigation
- **Design System**: Complete visual specification with tokens and components
- **Product Requirements Document**: Full PRD with user stories, flows, and technical specs
- **Mock Data**: JSON fixtures matching your API structure
- **Development Handoff**: Ready-to-use Claude Code prompts

### Platform Support
- iOS (SwiftUI)
- Android (Jetpack Compose)
- Cross-platform (React Native)
- Cross-platform (Flutter)
- Progressive Web Apps

## Installation

### For Claude.ai Users

1. Navigate to **Claude.ai → Settings → Skills**
2. Click **"Upload Custom Skill"**
3. Upload the `SKILL.md` file from this repository
4. The skill will be available in all your conversations

### For Claude API Users

1. Clone this repository
2. Include the skill content in your system prompt or as part of your tools configuration
3. Reference the skill when you need mobile app design and development deliverables

## Usage

### Quick Start

Simply tell Claude what you want to build:

```
I have a React web app for task management. 
Help me create a native iOS version.
```

```
I need to build a fitness tracking app for Android. 
I have the API documentation and brand guidelines.
```

```
Convert my e-commerce website into a React Native app.
Focus on the core shopping experience.
```

### The Process

The skill follows a structured 6-phase process:

1. **Discovery** → Understanding your inputs and requirements
2. **Audit** → Presenting design direction options with comparisons
3. **Prototype** → Building a working, exportable HTML prototype
4. **Specification** → Creating full design system + PRD + mock data
5. **Handoff** → Generating Claude Code-ready package with prompts
6. **Review** → Walking through deliverables and getting sign-off

### Example Workflow

**Input**: Existing React web app  
**Output**: 
- SwiftUI project structure
- Interactive prototype (HTML)
- Complete PRD with screen definitions
- Design specification document
- JSON mock data matching your API
- Claude Code handoff prompt

## Examples

### Web-to-Mobile Conversion

**Before**: React dashboard with analytics, user management, and reporting  
**After**: Native iOS app with:
- Tab bar navigation (replacing sidebar)
- Card-based layouts (replacing tables)
- Pull-to-refresh patterns
- Offline data caching
- Push notifications
- Biometric authentication

### From Concept to Code

**Input**: "I want to build a meditation app with guided sessions, progress tracking, and a subscription model"

**Output**:
- Complete PRD with 15 screens defined
- Interactive prototype showing all flows
- Design spec with calming color palette and typography
- Mock JSON with meditation sessions, user progress, subscription states
- Claude Code prompt to build the SwiftUI app

## What Makes This Different

### Thoughtful, Not Templated
- Design decisions trace back to product purpose
- No generic "app template" outputs
- Adapts to your specific domain and users

### Development-Ready
- Deliverables are immediately buildable
- Mock data matches real API structures
- Includes edge cases and error states
- Protocol-based architecture for easy API swapping

### Complete Handoff
- Developers can build without asking questions
- CEOs can understand what's being funded
- Design tokens ensure visual consistency
- Clear technical implementation guidance

## Repository Structure

```
claude-mobile-app-builder-skill/
├── SKILL.md                      # Main skill definition
├── references/                   # Reference templates
│   ├── design-directions.md      # Design comparison template
│   ├── design-spec-template.md   # Visual specification template
│   ├── prd-template.md           # PRD structure template
│   └── what-it-does.md           # Detailed capability overview
├── examples/                     # Example outputs (coming soon)
├── README.md                     # This file
└── LICENSE                       # MIT License
```

## Advanced Usage

### Custom Branding

If you have existing brand guidelines, the skill will:
- Extract colors, typography, and tone from your docs
- Ensure all designs stay within brand constraints
- Flag accessibility issues with brand colors
- Extend partial branding into a complete system

### Technology Preferences

Specify your tech stack:
- State management (Redux, Zustand, Riverpod, Provider)
- Navigation libraries (React Navigation, Jetpack Navigation)
- Backend framework integration
- Testing frameworks
- CI/CD pipeline requirements

### Conversion Strategies

For web-to-mobile conversions, choose your approach:
- **Exact Port**: Same features, native mobile UI
- **Adapted**: Core features, reimagined for mobile context
- **Subset**: Only critical features, optimized for mobile
- **Companion**: Mobile-specific features complementing web app

## Output Quality Standards

Every deliverable is verified for:
- ✅ Screen-to-PRD completeness
- ✅ Component specification consistency
- ✅ Mock data coverage for all states
- ✅ Color and typography consistency
- ✅ Edge case handling (empty states, errors, subscriptions)
- ✅ Standalone prototype functionality
- ✅ Claude Code prompt accuracy

## Contributing

Contributions are welcome! Areas for improvement:
- Additional platform support
- More reference templates
- Example project showcases
- Integration with design tools
- Enhanced accessibility checks

## License

MIT License - see [LICENSE](LICENSE) file for details

## Credits

Created as a Claude skill for comprehensive mobile app design and development workflow automation.

## Support

- **Issues**: Open an issue in this repository
- **Discussions**: Share your experience and outputs
- **Documentation**: See the `references/` folder for detailed templates

## Changelog

### v1.0.0 (2026-04-05)
- Initial public release
- Support for iOS, Android, React Native, Flutter
- Web-to-mobile conversion capability
- Complete design system generation
- Claude Code handoff integration
- Multi-input processing (code, docs, wireframes, APIs)

---

**Ready to build world-class mobile apps?** Upload this skill to Claude and start with any input you have.

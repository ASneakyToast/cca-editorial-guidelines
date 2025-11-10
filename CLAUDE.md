# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains editorial style guides, validation rules, and implementation documentation for the California College of the Arts (CCA) Content Management System. It provides comprehensive guidance for creating, validating, and formatting content across multiple channels (web, print, social media, etc.).

## Project Purpose

This repository contains:
- Editorial style guides and formatting rules for CCA communications
- Content field validation specifications for CMS implementation
- Media storytelling templates and database structures
- System instructions for AI-assisted content creation

## Repository Structure

### Core Documentation Files

- **system-instructions.md**: AI assistant behavior guidelines for creating CCA content
  - Smart template selection protocol
  - Automatic article search workflow for Media Redirect stories
  - Field population and error prevention strategies

- **CCA-Editorial-Style-Guide.md**: Comprehensive editorial style guide (105KB)
  - Complete style rules and formatting standards
  - Referenced by all other documentation

- **CCA-Content-Field-Validation-Rules.md**: Technical validation specifications
  - JavaScript validation functions for all content field types
  - Character limits, format requirements, and prohibited patterns
  - Cross-field dependency rules

- **CCA-Media-Storytelling-Templates-Database-Structure.md**: Template definitions
  - 11 content templates (T001-T011) with field requirements
  - Template-specific validation rules
  - Style rule quick references

- **CCA-CMS-Implementation-Notes.md**: CMS integration guidance
  - UX flows for validation warnings
  - Database schemas for tracking
  - Implementation phases and rollout plans

### Quick Reference Guides

- **CCA Editorial Pocket Style Cheat Sheet 11.2023.md**: Essential style rules summary
- **CCA-Common-Formatting-Errors-Quick-Reference.md**: Common mistakes and fixes
- **CCA-Title-Formatting-Quick-Reference-Card.md**: Title formatting decision tree
- **CCA-Editorial-Refinement-And-Style-Guidelines.md**: Advanced editorial principles

## Key Concepts

### Content Templates (11 Types)

1. **T001: Web Story** - Primary news/editorial content for CCA.edu
2. **T002: Print Feature** - Glance magazine articles
3. **T003: Social Media Post** - Instagram/Facebook content
4. **T004: Event Announcement** - Multi-channel event promotion
5. **T005: Program Page** - Academic program descriptions
6. **T006: Course Description** - Course catalog entries
7. **T007: Alumni Profile** - Alumni success stories
8. **T008: Exhibition Caption** - Gallery/artwork captions
9. **T009: Press Release** - Media distribution
10. **T010: Email Newsletter** - Alumni/community communications
11. **T011: Media Redirect** - External media coverage highlights

Each template has specific required fields, character limits, and formatting rules defined in `CCA-Media-Storytelling-Templates-Database-Structure.md`.

### Critical Validation Rules

#### Headline Formatting
- **Editorial headlines**: Sentence case, no terminal punctuation, 100 char max
- **Evergreen headlines**: Title case, 80 char max
- **Event titles**: Title case, 120 char max

#### Listing Fields (NEW - emphasized in documentation)
- **Listing Title**: 60-80 chars optimal, sentence case, must differ from main headline
- **Listing Description**: 120-160 chars optimal, complete sentences, must differ from intro text
- These appear in newsroom indexes and content modules

#### Institutional Title Formatting (Wattis Institute)
- **Multi-event programs/series**: *Italicize* (e.g., *Labor is on our mind*)
- **Individual talks/events**: "Quote" (e.g., "Labor History Bike Tour")
- **Initiative names**: No formatting (e.g., Capp Street Project)

See `CCA-Title-Formatting-Quick-Reference-Card.md` for complete decision tree.

#### Date/Time Formatting
- **Dates**: Month DD, YYYY (no ordinals like "1st" or "2nd")
- **Times**: H:MM am/pm (space before am/pm, use en dash for ranges)
- **Academic terms**: lowercase (fall 2024, spring 2025)

#### Alumni Designations
Format: `Name (Degree Program Year)`
Example: `Jane Doe (BFA Illustration 1998)`

### Editorial Best Practices

#### Present Tense Priority
Default to present tense for:
- Ongoing projects: "Students design posters"
- Recent achievements: "Alumni work wins recognition"
- Current exhibitions: "Gallery features contemporary sculpture"

#### Redundancy Prevention
Each content field should provide **unique information**:
- Listing Title → Newsworthy action/outcome
- Main Headline → Who/what/impact
- Introduction → Context and details
- Body → Background and significance

#### Authentic Language
Avoid hyperbolic phrases like "goes viral," "trending across Instagram," "breaking the internet"
Use grounded alternatives: "gains attention online," "shared widely," "generates response"

## Smart Template Selection (AI Assistants)

When helping create content, analyze user input for template indicators:

### Media Redirect (T011) Indicators
- "featured in," "mentioned in," "covered by"
- External publication names (Variety, Chronicle, etc.)
- **Action**: Automatically search for the article using web search
- Search format: `[Publication Name] CCA [topic/program]`

### Other Template Indicators
- "Announce" + future date → T001 or T004
- Platform names + "post" → T003
- "Event" + date + location → T004

See `system-instructions.md` for complete decision matrix.

## Validation Implementation Reference

The repository includes JavaScript validation functions in `CCA-Content-Field-Validation-Rules.md`:

- `validateEditorialHeadline(text)`
- `validateListingTitle(text, mainHeadline)`
- `validateListingDescription(text, introText, metaDescription)`
- `validateWattisFormatting(text)` - Detects quoted programs that should be italicized
- `validateExhibitionFormatting(text)`
- `validateSeriesFormatting(text)`
- `validateDate(dateStr)`
- `validateAlumniFormat(text)`

These are reference implementations for CMS developers.

## Important Style Rules Summary

### Capitalization
- Headlines: Sentence case (editorial) or Title case (evergreen)
- Seasons: lowercase (fall, spring, summer)
- Job titles: Only capitalize before name, not after

### Punctuation
- Serial comma: Always use (Oxford comma)
- En dash (–): Ranges (10–20, 2–4 pm)
- Em dash (—): Asides (no spaces around it)
- Hyphens: Compound adjectives (full-length manuscript)

### Numbers
- Spell out 1-9, use numerals for 10+
- Always use numerals for: money, percentages, dates, times, phone numbers, units
- No ordinals in dates (September 1, not September 1st)

### Contact Information
- Phone: +1 XXX-XXX-XXXX (hyphens required)
- Email: lowercase, flag non-cca.edu addresses
- URLs: No http://, no trailing slash

## Common Mistakes to Avoid

1. **Title formatting errors**:
   - ❌ "Labor is on our mind" (program) → ✓ *Labor is on our mind*
   - ❌ *Labor History Bike Tour* (individual event) → ✓ "Labor History Bike Tour"

2. **Redundancy across fields**:
   - Don't repeat the same descriptors in listing title, headline, and intro

3. **Date formatting**:
   - ❌ February 1st, 2024 → ✓ February 1, 2024
   - ❌ Feb. 1, 2024 → ✓ February 1, 2024

4. **Alumni format**:
   - ❌ Jane Smith, BFA 2019 → ✓ Jane Smith (BFA Illustration 2019)

5. **Listing fields**:
   - Listing title cannot be identical to main headline
   - Listing description cannot duplicate intro text or meta description

## Working with This Repository

### When Adding New Content
1. Identify the appropriate template (T001-T011)
2. Reference the template's required fields in `CCA-Media-Storytelling-Templates-Database-Structure.md`
3. Follow validation rules in `CCA-Content-Field-Validation-Rules.md`
4. Cross-reference style guide for specific formatting questions

### When Updating Validation Rules
1. Update `CCA-Content-Field-Validation-Rules.md` with new validation logic
2. Update `CCA-CMS-Implementation-Notes.md` if CMS behavior changes
3. Update quick reference guides if user-facing rules change
4. Maintain consistency across all documentation

### When Creating Content Examples
Use realistic CCA scenarios:
- Student/alumni achievements
- Exhibition announcements
- Program descriptions
- Faculty/alumni profiles
- External media coverage (Media Redirects)

## Contact Information (per documentation)

**Technical Implementation**: CMS Development Team
**Editorial Rules**: Marketing & Communications (communications@cca.edu)
**Style Guide Reference**: CCA-Editorial-Style-Guide.md

## Version Information

Last comprehensive update: November 2024
Key additions in latest version:
- Listing title and listing description field requirements
- Enhanced redundancy validation
- Institutional title formatting (Wattis-specific)
- Media Redirect template (T011) with automatic article search
- Present tense priority guidelines
- Authentic language guidelines (anti-hype validation)

# CCA Editorial Guidelines

Editorial style guides, validation rules, and content templates for California College of the Arts (CCA) Content Management System. Designed to support both human editors and AI-assisted content creation.

## Overview

This repository provides comprehensive guidance for creating, validating, and formatting content across all CCA communication channels including web, print, social media, and email. It includes:

- **11 content templates** with specific field requirements and validation rules
- **Editorial style guides** covering formatting, punctuation, voice, and tone
- **Validation specifications** for CMS implementation
- **Quick reference guides** for common formatting decisions
- **AI assistant instructions** for automated content creation

## File Structure

### Core Documentation

| File | Purpose |
|------|---------|
| **CLAUDE.md** | Entry point for AI assistants working with this repository. High-level architecture and key concepts. |
| **system-instructions.md** | AI assistant behavior guidelines including smart template selection and automatic article search workflows. |
| **CCA-Editorial-Style-Guide.md** | Comprehensive style guide (105KB). Complete formatting rules, referenced by all other documentation. |
| **CCA-Content-Field-Validation-Rules.md** | Technical validation specifications with JavaScript functions for all content field types. Character limits, format requirements, cross-field dependencies. |
| **CCA-Media-Storytelling-Templates-Database-Structure.md** | Definitions for 11 content templates (T001-T011) with required/optional fields and template-specific rules. |
| **CCA-CMS-Implementation-Notes.md** | CMS integration guidance including UX flows, database schemas, and rollout plans. |

### Quick Reference Guides

| File | Purpose |
|------|---------|
| **CCA Editorial Pocket Style Cheat Sheet 11.2023.md** | Essential style rules summary. Top formatting guidelines for headlines, punctuation, dates, and numbers. |
| **CCA-Title-Formatting-Quick-Reference-Card.md** | Decision tree for formatting titles (italics vs quotes vs no formatting). Includes Wattis Institute-specific rules. |
| **CCA-Common-Formatting-Errors-Quick-Reference.md** | Common mistakes and corrections. |
| **CCA-Editorial-Refinement-And-Style-Guidelines.md** | Advanced editorial principles including redundancy prevention, present tense priority, and conciseness standards. |

## Content Templates

The repository defines 11 templates for different content types:

- **T001: Web Story** - News/editorial content for CCA.edu
- **T002: Print Feature** - Glance magazine articles
- **T003: Social Media Post** - Instagram/Facebook content
- **T004: Event Announcement** - Multi-channel event promotion
- **T005: Program Page** - Academic program descriptions
- **T006: Course Description** - Course catalog entries
- **T007: Alumni Profile** - Alumni success stories
- **T008: Exhibition Caption** - Gallery/artwork captions
- **T009: Press Release** - Media distribution
- **T010: Email Newsletter** - Alumni/community communications
- **T011: Media Redirect** - External media coverage highlights

Each template specifies required fields, character limits, and formatting rules.

## Usage Examples

### "I need to format a headline"

**For editorial content (news stories, blog posts):**
- Use sentence case (only first word capitalized)
- No terminal punctuation
- Max 100 characters
- See: `CCA Editorial Pocket Style Cheat Sheet 11.2023.md` → "Making headlines"

**For evergreen content (program pages, landing pages):**
- Use title case
- No terminal punctuation
- Max 80 characters

### "I'm creating a Media Redirect story"

1. Reference **T011: Media Redirect** template in `CCA-Media-Storytelling-Templates-Database-Structure.md`
2. Follow the smart template selection in `system-instructions.md` → "Automatic Article Search Protocol"
3. Check title formatting for arts/cultural content (exhibitions, programs, etc.)
4. Validate listing fields are unique from main headline/intro

### "How do I format Wattis Institute program titles?"

See `CCA-Title-Formatting-Quick-Reference-Card.md` → "WATTIS INSTITUTE SPECIFIC":
- **Multi-event programs/series**: *Italicize* (e.g., *Labor is on our mind*)
- **Individual events**: "Quote" (e.g., "Labor History Bike Tour")
- **Initiative names**: No formatting (e.g., Capp Street Project)

### "What's the correct alumni format?"

Format: `Name (Degree Program Year)`

Example: `Jane Doe (BFA Illustration 1998)`

See `CCA-Content-Field-Validation-Rules.md` → "Alumni Designations"

### "I need to validate headline fields"

See `CCA-Content-Field-Validation-Rules.md` for validation functions:
- `validateEditorialHeadline(text)`
- `validateListingTitle(text, mainHeadline)`
- `validateListingDescription(text, introText, metaDescription)`

Also check for:
- Redundancy across listing title, headline, and intro
- Present tense usage
- Avoiding hyperbolic language

See `CCA-Editorial-Refinement-And-Style-Guidelines.md` for enhanced validation rules.

### "How do I format dates and times?"

**Dates**: Month DD, YYYY (no ordinals)
- ✓ February 1, 2024
- ✗ February 1st, 2024

**Times**: H:MM am/pm (space before am/pm)
- ✓ 10 am–4:30 pm
- ✗ 10am - 4:30pm

**Academic terms**: lowercase
- ✓ fall 2024
- ✗ Fall 2024

See `CCA Editorial Pocket Style Cheat Sheet 11.2023.md` → "Numbers and time"

## Key Style Rules

### Capitalization
- Editorial headlines: Sentence case
- Evergreen headlines: Title case
- Seasons: lowercase (fall, spring, summer)
- Job titles: Only capitalize before name

### Punctuation
- Always use serial comma (Oxford comma)
- En dash (–) for ranges: 10–20, 2–4 pm
- Em dash (—) for asides: no spaces around it
- Hyphens for compound adjectives: full-length manuscript

### Editorial Best Practices
- **Present tense priority**: "Students design" not "Students designed"
- **Redundancy prevention**: Each field (listing title, headline, intro) should provide unique information
- **Authentic language**: Avoid "goes viral," "trending," "breaking the internet"

## For CMS Developers

Validation functions are provided as JavaScript reference implementations in `CCA-Content-Field-Validation-Rules.md`.

Implementation guidance including UX flows, database schemas, and rollout phases is in `CCA-CMS-Implementation-Notes.md`.

## For AI Assistants

Start with `CLAUDE.md` for repository architecture and key concepts, then reference `system-instructions.md` for content creation workflows including smart template selection and automatic article search protocols.

## Contact

**Editorial Rules**: Marketing & Communications (communications@cca.edu)
**Style Guide Reference**: CCA-Editorial-Style-Guide.md

## Version

Last updated: November 2024

Key additions in latest version:
- Listing title and listing description field requirements
- Enhanced redundancy validation
- Institutional title formatting (Wattis-specific)
- Media Redirect template (T011) with automatic article search
- Present tense priority guidelines
- Authentic language guidelines (anti-hype validation)

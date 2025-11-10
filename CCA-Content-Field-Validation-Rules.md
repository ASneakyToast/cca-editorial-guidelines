# CCA Content Field Validation Rules

## Universal Field Validation Rules

### Text Field Types

#### 1. Headlines & Titles

**Editorial Headlines (News, Stories, Blogs)**
- **Character limit**: 100 characters max
- **Case validation**: Must be sentence case (only first letter and proper nouns capitalized)
- **Punctuation rules**: 
  - No terminal punctuation (., !, ?)
  - Exception: Can end with ? or ! if appropriate
  - No colons or semicolons
  - Em dashes allowed with no spaces
- **Prohibited elements**:
  - No ampersands (&) unless part of official name
  - No "Click here" or similar generic CTAs
  - No ALL CAPS unless stylistic choice
- **Required elements**: At least 3 words

**Evergreen Headlines (Program Pages, Landing Pages)**
- **Character limit**: 80 characters max
- **Case validation**: Must be title case
- **Same punctuation and prohibited rules as above**

**Event Titles**
- **Character limit**: 120 characters max
- **Case validation**: Must be title case
- **Specific format**: Can include colons for subtitles
- **Date/time validation**: Cannot include dates/times in title

#### 2. Listing Fields (NEW)

**Listing Titles**
- **Purpose**: Display title when story appears in newsroom index, category pages, or featured content modules
- **Character limit**: 60-80 characters (optimal), 90 characters (hard maximum)
- **Character minimum**: 20 characters
- **Case validation**: Must be sentence case (only first letter and proper nouns capitalized)
- **Punctuation rules**: 
  - No terminal punctuation (., !, ?)
  - Exception: Can end with ? if appropriate
  - No colons or semicolons
  - Em dashes allowed with no spaces
- **Content validation**:
  - Cannot be identical to main story headline
  - Must contain at least one different keyword/phrase from main headline
  - Should focus on newsworthiness/impact rather than full context
- **Prohibited elements**:
  - No "BREAKING:" or "UPDATE:" prefixes
  - No date/time references (these become outdated)
  - No ampersands (&) unless part of official name
  - No ellipses (...)
- **Required elements**: 
  - At least 3 words
  - Must include subject/topic identification

**Listing Descriptions**
- **Purpose**: Brief summary that appears below listing title in content indexes
- **Character limit**: 120-160 characters (optimal), 180 characters (hard maximum)
- **Character minimum**: 80 characters
- **Sentence validation**:
  - Must be complete sentence(s)
  - Must start with capital letter
  - Must end with terminal punctuation
- **Content validation**:
  - Cannot duplicate introduction text
  - Cannot duplicate meta description
  - Should provide unique value/context
  - Should complement listing title without repetition
- **Prohibited elements**:
  - No "Click here" or "Read more" CTAs
  - No questions (save for listing title if needed)
  - No date-specific language ("today", "yesterday")
  - No first-person language
- **Tense requirement**: Present tense preferred

**Cross-Field Validation for Listings**
- Combined character count should not exceed 240 characters
- Should not repeat the same key terms more than once across both fields
- Together should provide complete context without redundancy
- Listing title keywords should appear in main headline or intro
- All four fields (listing title, listing description, headline, intro) should offer unique value

#### 3. Body Copy & Descriptions

**Standard Body Copy**
- **Character minimum**: 50 characters
- **Sentence validation**: 
  - Must start with capital letter
  - Must end with terminal punctuation
  - Average sentence length: 15-25 words (warning if exceeded)
- **Paragraph validation**:
  - Single space between sentences
  - No indentation
  - Maximum 5 sentences per paragraph recommended
- **Tense validation**: Flag future tense, suggest present tense alternatives
- **Voice validation**: Flag passive voice constructions

**Course Descriptions**
- **Character limit**: 500 characters
- **Required format**: Must start with "In this course, students"
- **Tense requirement**: Present tense only
- **Prohibited phrases**: "will learn", "will explore", "will be able to"

#### 4. Names & Identifiers

**Person Names**
- **Format validation**: First_Name Last_Name
- **Character set**: Letters, spaces, hyphens, apostrophes only
- **Title validation**: 
  - If title included, must precede name
  - Only capitalize if before name
  - Flag titles after names for review
- **Suffix handling**: Jr., Sr., III (no comma before Jr./Sr.)

**Alumni Designations**
- **Required format**: Name (Degree Program Year)
- **Degree validation**: Must match approved degree list
- **Year validation**: 1907-2099
- **Multiple degrees**: Comma separated, dual degrees use "and"
- **Examples**:
  - Valid: Jane Doe (BFA Illustration 1998)
  - Valid: John Smith (MA Visual and Critical Studies 2020)
  - Invalid: Jane Doe (BFA in Illustration, 1998)

**Program Names**
- **Validation against**: Approved program list
- **Format rules**:
  - Formal: "BFA in Graphic Design"
  - Informal: "Graphic Design program"
  - Web nav: "Graphic & Design" (& allowed)

#### 5. Dates & Times

**Date Fields**
- **Format**: Month DD, YYYY
- **Month validation**: Full month name required (not Jan, Feb)
- **Day validation**: No ordinal indicators (1st, 2nd, 3rd)
- **Year validation**: 4-digit year required
- **Range format**: Month DD–DD, YYYY (en dash required)
- **Prohibited**: February 29 (unless valid leap year)

**Time Fields**
- **Format**: H:MM am/pm
- **Space requirement**: Space between number and am/pm
- **Range format**: H:MM am–H:MM pm (en dash, no spaces)
- **Special cases**:
  - "noon" not "12 pm"
  - "midnight" not "12 am"
- **24-hour format**: Not permitted

**Academic Terms**
- **Season validation**: lowercase (fall, spring, summer)
- **Year format**: fall 2024 (no comma)
- **Prohibited**: "Fall 2024", "fall semester 2024"

#### 6. Contact Information

**Phone Numbers**
- **Format**: +1 XXX-XXX-XXXX
- **Validation**: Hyphens required, no dots or spaces
- **International**: Must include +1 prefix

**Email Addresses**
- **Format validation**: Standard email regex
- **Domain check**: Flag non-cca.edu addresses
- **Case**: Always lowercase

**URLs**
- **Format**: No http://, no trailing slash
- **Case sensitive**: Preserve case as needed
- **Validation**: No angle brackets, no underlining

#### 7. Numeric Fields

**Course Units**
- **Range**: 0.5-12
- **Format**: Always use numerals
- **Decimal**: Allowed (.5 increments)

**Dimensions**
- **Format**: H x W x D inches
- **Spacing**: Spaces around x
- **Fractions**: Required (not decimals)
- **Units**: Always spell out "inches"

**Money**
- **Format**: $X,XXX
- **Thousands**: Comma required
- **Cents**: Only if not .00
- **International**: Add USD with space

**Percentages**
- **Format**: XX% (no space)
- **Range**: 0-100
- **Decimal**: One place maximum

#### 8. Special Content Fields

**Image Credits**
- **Required format**: "Photo by First Last/CCA" or "Photo courtesy of Source"
- **Copyright**: © symbol when required
- **Validation**: Must include photo credit

**Artwork Captions**
- **Run-in style**: Artist, *Title*, Year. Medium, dimensions. Credit.
- **Checklist style**: Each element on new line
- **Title validation**: Must be italicized or in quotes
- **Year validation**: 4-digit year

**Social Media Tags**
- **Instagram**: @username (alphanumeric + underscore only)
- **Hashtags**: #lowercase (no spaces, alphanumeric only)
- **Platform validation**: Check against approved platform list

#### 9. Institutional Content Validation

**Wattis Institute Program Titles**

```javascript
// Wattis Exhibition/Program Title Validation
function validateWattisFormatting(text) {
  const errors = [];
  const warnings = [];

  // Common Wattis program/exhibition keywords
  const programKeywords = [
    'research program',
    'exhibition',
    'lecture series',
    'public programs',
    'fall programs',
    'spring programs'
  ];

  // Check for quoted titles that should be italicized
  if (text.includes('Wattis')) {
    const quotedPhrases = text.match(/"([^"]+)"/g);

    if (quotedPhrases) {
      quotedPhrases.forEach(quoted => {
        // Check if this is likely a program/exhibition title
        const context = text.substring(
          Math.max(0, text.indexOf(quoted) - 50),
          text.indexOf(quoted) + quoted.length + 50
        );

        const isProbablyProgram = programKeywords.some(keyword =>
          context.toLowerCase().includes(keyword)
        );

        if (isProbablyProgram) {
          warnings.push(
            `Wattis programs and exhibitions should be italicized, not quoted: ${quoted}. ` +
            `Change to italics if this is a program, exhibition, or series title.`
          );
        }
      });
    }
  }

  return { errors, warnings };
}

// Exhibition Title Format Validation
function validateExhibitionFormatting(text) {
  const warnings = [];

  // Keywords that often precede exhibition titles
  const exhibitionPrecursors = [
    'exhibition',
    'exhibit',
    'show',
    'on view',
    'on display',
    'curated by',
    'featuring'
  ];

  // Find quoted phrases
  const quotedPhrases = text.match(/"([^"]+)"/g);

  if (quotedPhrases) {
    quotedPhrases.forEach(quoted => {
      const beforeQuote = text.substring(
        Math.max(0, text.indexOf(quoted) - 30),
        text.indexOf(quoted)
      ).toLowerCase();

      const hasExhibitionContext = exhibitionPrecursors.some(word =>
        beforeQuote.includes(word)
      );

      if (hasExhibitionContext) {
        warnings.push(
          `Exhibition titles should be italicized, not quoted: ${quoted}`
        );
      }
    });
  }

  return warnings;
}

// Multi-Event Series Detection
function validateSeriesFormatting(text) {
  const warnings = [];

  const seriesIndicators = [
    'series',
    'program series',
    'lecture series',
    'screening series',
    'multi-part',
    'six-month',
    'year-long'
  ];

  const quotedPhrases = text.match(/"([^"]+)"/g);

  if (quotedPhrases) {
    quotedPhrases.forEach(quoted => {
      const context = text.substring(
        Math.max(0, text.indexOf(quoted) - 40),
        text.indexOf(quoted) + quoted.length + 40
      ).toLowerCase();

      const isSeries = seriesIndicators.some(indicator =>
        context.includes(indicator)
      );

      if (isSeries) {
        warnings.push(
          `Multi-event series should be italicized, not quoted: ${quoted}`
        );
      }
    });
  }

  return warnings;
}

// Comprehensive Institutional Formatting Check
function validateInstitutionalFormatting(text) {
  const allWarnings = [];

  // Run all institutional checks
  const wattisCheck = validateWattisFormatting(text);
  const exhibitionCheck = validateExhibitionFormatting(text);
  const seriesCheck = validateSeriesFormatting(text);

  // Combine all warnings
  allWarnings.push(...wattisCheck.warnings);
  allWarnings.push(...exhibitionCheck);
  allWarnings.push(...seriesCheck);

  // Remove duplicates
  const uniqueWarnings = [...new Set(allWarnings)];

  return {
    errors: wattisCheck.errors,
    warnings: uniqueWarnings
  };
}
```

**Implementation Notes**

These validation rules should run on:
- Introduction text fields
- Body copy fields
- Summary fields
- Any field that may contain exhibition/program titles

**Warning Priority:**
- Wattis-specific checks: HIGH (institutional content)
- General exhibition checks: MEDIUM
- Series checks: MEDIUM

**Auto-suggestion Feature:**

When validation detects quoted text that should be italicized, provide:

```
WARNING: "Labor is on our mind" appears to be a program title and should be italicized.

SUGGESTED FIX: *Labor is on our mind*

REASONING: Multi-month research programs with exhibitions and events are italicized per CCA style guide.
```

## Validation Rule Implementation

### Error Levels

1. **ERROR** (Blocks submission)
   - Missing required fields
   - Invalid format (dates, phone, email)
   - Exceeds character limits
   - Unapproved program/degree names

2. **WARNING** (Allows submission with flag)
   - Style guide preferences (passive voice, future tense)
   - Non-optimal formatting
   - Missing optional but recommended fields

3. **INFO** (Suggestions only)
   - Alternative phrasing
   - SEO improvements
   - Accessibility enhancements

### Validation Logic Examples

```javascript
// Headline Validation Example
function validateEditorialHeadline(text) {
  const errors = [];
  const warnings = [];
  
  // Character limit
  if (text.length > 100) {
    errors.push("Headline exceeds 100 characters");
  }
  
  // Sentence case check
  if (!/^[A-Z][a-z]/.test(text) && !/^[0-9]/.test(text)) {
    errors.push("Headlines must be in sentence case");
  }
  
  // Terminal punctuation
  if (/[.,:;]$/.test(text) && !/[?!]$/.test(text)) {
    errors.push("Remove terminal punctuation from headline");
  }
  
  // Ampersand check
  if (/&/.test(text) && !isApprovedCompanyName(text)) {
    warnings.push("Use 'and' instead of '&' in headlines");
  }
  
  return { errors, warnings };
}

// Listing Title Validation Example (NEW)
function validateListingTitle(text, mainHeadline) {
  const errors = [];
  const warnings = [];
  
  // Character limits
  if (text.length < 20) {
    errors.push("Listing title must be at least 20 characters");
  }
  if (text.length > 90) {
    errors.push("Listing title exceeds 90 character maximum");
  }
  if (text.length > 80) {
    warnings.push("Listing title exceeds optimal length (80 chars)");
  }
  
  // Uniqueness check
  if (text === mainHeadline) {
    errors.push("Listing title cannot be identical to main headline");
  }
  
  // Date reference check
  if (/today|yesterday|tomorrow/i.test(text)) {
    errors.push("Listing titles should not contain date-specific language");
  }
  
  return { errors, warnings };
}

// Listing Description Validation Example (NEW)
function validateListingDescription(text, introText, metaDescription) {
  const errors = [];
  const warnings = [];
  
  // Character limits
  if (text.length < 80) {
    errors.push("Listing description must be at least 80 characters");
  }
  if (text.length > 180) {
    errors.push("Listing description exceeds 180 character maximum");
  }
  if (text.length < 120 || text.length > 160) {
    warnings.push("Optimal listing description length is 120-160 characters");
  }
  
  // Terminal punctuation
  if (!/[.!?]$/.test(text)) {
    errors.push("Listing description must end with terminal punctuation");
  }
  
  // Duplication check
  if (text === introText || text === metaDescription) {
    errors.push("Listing description must be unique from intro text and meta description");
  }
  
  // CTA check
  if (/click here|read more/i.test(text)) {
    errors.push("Avoid generic CTAs in listing descriptions");
  }
  
  return { errors, warnings };
}

// Date Validation Example
function validateDate(dateStr) {
  const errors = [];
  
  // Format check
  const datePattern = /^(January|February|March|April|May|June|July|August|September|October|November|December) \d{1,2}, \d{4}$/;
  
  if (!datePattern.test(dateStr)) {
    errors.push("Date must be in format: Month DD, YYYY");
  }
  
  // No ordinals
  if (/\d(st|nd|rd|th)/.test(dateStr)) {
    errors.push("Remove ordinal indicators (st, nd, rd, th) from dates");
  }
  
  // February 29 check
  if (dateStr.includes("February 29")) {
    const year = parseInt(dateStr.match(/\d{4}/)[0]);
    if (!isLeapYear(year)) {
      errors.push("February 29 is not valid for non-leap years");
    }
  }
  
  return errors;
}

// Alumni Format Validation
function validateAlumniFormat(text) {
  const pattern = /^(.+) \((BFA|BA|BArch|MFA|MA|MArch|MAAD|MBA|MDes) ([\w\s&]+) \d{4}\)$/;
  
  if (!pattern.test(text)) {
    return "Alumni format must be: Name (Degree Program Year)";
  }
  
  // Check against approved programs
  const matches = text.match(pattern);
  const program = matches[3];
  
  if (!approvedPrograms.includes(program)) {
    return `"${program}" is not a recognized program name`;
  }
  
  return null;
}
```

### Cross-Field Dependencies

1. **Image + Caption + Credit**
   - If image exists, caption required
   - If caption exists, credit required
   - Alt text required for all images

2. **Event Fields**
   - If event date exists, time required
   - If time exists, location required
   - If virtual event, platform/link required

3. **Program Page Dependencies**
   - If degree program, application deadline required
   - If undergraduate, units must total 120
   - If graduate, thesis requirement field needed

4. **Listing Fields Dependencies (NEW)**
   - If story publishes to newsroom, listing title required
   - If listing title exists, listing description required
   - Listing fields must differ from main content fields

### Auto-Correction Rules

1. **Capitalization**
   - Auto-capitalize first letter of sentences
   - Auto-lowercase "fall", "spring", "summer"
   - Auto-correct "President" to "president" after name

2. **Spacing**
   - Remove double spaces
   - Add space before am/pm
   - Remove spaces around em dashes

3. **Punctuation**
   - Convert straight quotes to smart quotes
   - Convert -- to em dash
   - Convert hyphen in ranges to en dash

4. **Common Replacements**
   - "click here" → suggest specific CTA
   - "CCA's" → "California College of the Arts'"
   - "download the PDF" → "download the file"

### Special Validation Contexts

### Media Redirect Validation Rules

**Headline Validation**
- Maximum 80 characters (shorter than standard web story)
- Focus on achievement/news, not publication name
- Same sentence case and punctuation rules apply

**Body Copy Validation**
- Summary body: 100-200 words required
- Total content: max 300 words (excluding headlines/captions)
- Flag if summary too closely matches source language
- Warn if passive voice exceeds 20%

**External Link Validation**
- Required: At least one external source link
- Format validation: Must be complete URL with https://
- Link text must include publication name
- Flag common paywall domains with warning
- Require rel="noopener" and target="_blank"

**Attribution Requirements**
- Publication name must appear in intro or first paragraph
- Copyright validation: Flag quotes exceeding 15 words
- Link CTA must clearly indicate external destination
- Format: "Read the full story in [Publication Name]"

**Cross-Field Dependencies**
- If external link exists, publication name required in body
- If quote included, attribution required
- If multiple external links, each needs unique CTA text

**Web-Only Fields**
- Meta descriptions: 155 character limit
- URL slugs: lowercase, hyphens only
- Alt text: Required, descriptive, <125 characters

**Print-Only Fields**
- Column width specifications
- Bleed requirements
- Color space validation (CMYK)

**Social Media Fields**
- Platform-specific character limits
- Hashtag limits (#)
- @ mention validation

## Character Count Recommendations for Listing Fields

### Based on Common Newsroom Display Patterns:

**Homepage Featured Story Module**
- Listing Title: 65-75 characters optimal (displays without truncation)
- Listing Description: 140-150 characters optimal (shows 2 lines on desktop)

**Category Page Grid View**
- Listing Title: 55-65 characters optimal (fits standard card width)
- Listing Description: 120-130 characters optimal (maintains visual hierarchy)

**Mobile Newsroom View**
- Listing Title: 50-60 characters optimal (single line on most devices)
- Listing Description: 110-120 characters optimal (prevents excessive scrolling)

**Related Stories Module**
- Listing Title: 45-55 characters optimal (sidebar display)
- Listing Description: Often hidden, but if shown: 100-110 characters

### Character Count Quick Reference:

| Display Context | Listing Title | Listing Description |
|----------------|---------------|-------------------|
| Optimal (all contexts) | 60-65 chars | 130-140 chars |
| Homepage featured | 65-75 chars | 140-150 chars |
| Category pages | 55-65 chars | 120-130 chars |
| Mobile view | 50-60 chars | 110-120 chars |
| Absolute maximum | 90 chars | 180 chars |
| Absolute minimum | 20 chars | 80 chars |

### Writing Tips for Character Limits:

**For Listing Titles**:
- Remove articles (a, an, the) when possible
- Use active voice to save characters
- Replace "and" with commas in lists
- Abbreviate known terms (CCA, MFA, etc.)

**For Listing Descriptions**:
- Lead with the most newsworthy element
- Use numerals for all numbers
- Eliminate redundant phrases
- Choose shorter synonyms when equal in clarity

## Testing Validation Rules

### Test Cases by Field Type

1. **Valid Entries** - Should pass without errors
2. **Edge Cases** - Should handle gracefully
3. **Invalid Entries** - Should produce specific error messages
4. **Warning Cases** - Should flag but allow submission

### Validation Report Format

```
FIELD: Headline
VALUE: "exploring the intersection of Art and Technology"
STATUS: ERROR
ISSUES:
- Must use sentence case (capitalize first letter)
- Consider shortening (currently 47 characters)

FIELD: Listing Title
VALUE: "Animation alum wins Sundance Film Festival award"
STATUS: PASS
NOTES:
- Length: 49 characters (optimal range)
- Unique from main headline
- Contains newsworthy focus

FIELD: Listing Description  
VALUE: "Sasha Chen received the Short Film Jury Award for innovative work"
STATUS: ERROR
ISSUES:
- Must end with terminal punctuation
- Consider expanding (currently 66 characters, optimal is 120-160)

FIELD: Event Date  
VALUE: "February 1st, 2024"
STATUS: ERROR
ISSUES:
- Remove ordinal indicator "st" from date
- Use format: February 1, 2024

FIELD: Alumni Credit
VALUE: "Jane Smith, BFA 2019"
STATUS: ERROR
ISSUES:
- Use format: Jane Smith (BFA Program 2019)
- Specify program name
```

### Listing Field Examples for Testing

**VALID Examples:**
- Listing Title: "Animation alum wins Sundance Film Festival award" (49 chars)
- Listing Description: "Sasha Chen (BFA Animation 2019) received the Short Film Jury Award for her work examining cultural identity through innovative stop-motion methods." (146 chars)

**INVALID Examples:**
- Listing Title: "BREAKING: Major Award Win!" (violates no prefix rule)
- Listing Description: "Click here to read more about this exciting news" (generic CTA, no terminal punctuation)

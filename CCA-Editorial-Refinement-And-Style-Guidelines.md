# CCA Editorial Refinement & Style Guidelines

## Core Editorial Principles (Based on Claude Story Feedback)

### 1. Present Tense Priority
**Rule**: Default to present tense throughout stories
- "Students design" not "Students designed" 
- "CCA artwork celebrating Claude's birthday go viral" not "went viral"
- "Faculty lead workshops" not "led workshops"

**Validation**: Flag past tense verbs, suggest present alternatives

### 2. Redundancy Elimination
**Rule**: Don't repeat descriptive information across headline, listing title, and intro
- If "albino alligator" appears in intro, use "Claude" in headline
- If location appears in headline, don't repeat in subhead
- Each field should add NEW information

**Validation**: 
- Flag repeated keywords across headline/listing title/intro
- Suggest removal of redundant descriptors
- Warn when same noun appears in multiple headline fields

### 3. Authentic Language Over Hype
**Prohibited Phrases**:
- "trending across Instagram"
- "worldwide viewers" 
- "goes viral" (unless factually verified)
- "breaking the internet"
- "everyone is talking about"

**Preferred Alternatives**:
- "shared widely on social media"
- "gained attention online"
- "reached audiences across platforms"
- "generated positive response"

**Validation**: Flag hyperbolic language, suggest grounded alternatives

### 4. Concise Writing Standards
**Target**: Maximum impact with minimum words
- Remove unnecessary adjectives
- Combine related clauses
- Use active voice
- Eliminate filler phrases

**Warning Triggers**:
- Sentences over 25 words
- More than 3 adjectives in a sentence
- Phrases like "in order to", "it is important that"
- Repeated use of "and" in single sentence

## Updated Field Validation Rules

### Headline Fields - Enhanced Rules

#### Cross-Field Redundancy Check (NEW)
```javascript
function validateFieldRedundancy(headline, listingTitle, introText) {
  const warnings = [];
  
  // Extract key nouns from each field
  const headlineNouns = extractNouns(headline);
  const listingNouns = extractNouns(listingTitle);
  const introNouns = extractNouns(introText);
  
  // Check for repeated descriptors
  const commonDescriptors = findCommonWords(headlineNouns, introNouns);
  
  if (commonDescriptors.length > 2) {
    warnings.push(`Consider removing repeated terms: ${commonDescriptors.join(', ')}`);
  }
  
  // Specific redundancy patterns
  if (headline.includes('albino alligator') && introText.includes('albino alligator')) {
    warnings.push("Use 'Claude' in headline if 'albino alligator' appears in intro");
  }
  
  return warnings;
}
```

#### Hype Language Detection (NEW)
```javascript
const hypeWords = [
  'trending across',
  'worldwide viewers',
  'goes viral',
  'viral',
  'breaking the internet',
  'everyone is talking',
  'taking over',
  'sweeping the nation'
];

function validateHypeLanguage(text) {
  const warnings = [];
  
  hypeWords.forEach(phrase => {
    if (text.toLowerCase().includes(phrase)) {
      warnings.push(`Consider more grounded language instead of "${phrase}"`);
    }
  });
  
  return warnings;
}
```

#### Wordiness Check (NEW)
```javascript
function validateConciseness(text) {
  const warnings = [];
  const sentences = text.split(/[.!?]+/);
  
  sentences.forEach((sentence, index) => {
    const wordCount = sentence.trim().split(/\s+/).length;
    
    if (wordCount > 25) {
      warnings.push(`Sentence ${index + 1} is ${wordCount} words. Consider breaking into shorter sentences.`);
    }
    
    // Check for wordy phrases
    const wordyPhrases = {
      'in order to': 'to',
      'it is important that': '',
      'due to the fact that': 'because',
      'at this point in time': 'now',
      'for the purpose of': 'to'
    };
    
    Object.keys(wordyPhrases).forEach(phrase => {
      if (sentence.toLowerCase().includes(phrase)) {
        warnings.push(`Consider replacing "${phrase}" with "${wordyPhrases[phrase] || 'simpler phrasing'}"`);
      }
    });
  });
  
  return warnings;
}
```

### Enhanced Listing Title Rules

#### Information Hierarchy Validation (NEW)
```javascript
function validateInformationHierarchy(listingTitle, headline, intro) {
  const errors = [];
  const warnings = [];
  
  // Listing title should complement, not repeat headline
  const similarity = calculateSimilarity(listingTitle, headline);
  
  if (similarity > 70) {
    errors.push("Listing title too similar to main headline. Focus on different angle or impact.");
  }
  
  // Listing title should focus on newsworthiness
  const newsworthy_indicators = ['celebrates', 'wins', 'creates', 'launches', 'receives', 'announces'];
  const hasNewsValue = newsworthy_indicators.some(word => listingTitle.toLowerCase().includes(word));
  
  if (!hasNewsValue) {
    warnings.push("Consider leading with the newsworthy action or outcome");
  }
  
  return { errors, warnings };
}
```

## Style Guide Updates

### Present Tense Guidelines (Enhanced)

**When to Use Present Tense**:
- Ongoing projects: "Students design posters for local campaign"
- Recent achievements: "Alumni work wins national recognition"
- Current exhibitions: "New gallery features contemporary sculpture"
- Describing artwork: "The installation explores themes of identity"

**When Past Tense is Acceptable**:
- Specific completed events: "The exhibition opened last Friday"
- Historical context: "Founded in 1907, CCA has..."
- Quoted speech: "The artist said the work reflected..."

### Redundancy Prevention Guidelines

#### Information Distribution Strategy
- **Listing Title**: Lead with newsworthy action/outcome
- **Main Headline**: Focus on who/what/impact
- **Introduction**: Provide context and details
- **Body**: Expand with background and significance

#### Example Application:
**Original (Redundant)**:
- Listing Title: "SF's famous white alligator celebrates with CCA student art"
- Headline: "CCA artists create viral posters for Claude the albino alligator's 30th birthday"
- Intro: "California College of the Arts students and faculty designed limited-edition screen prints for San Francisco's beloved white alligator Claude..."

**Improved (Distributed Information)**:
- Listing Title: "CCA celebrates Claude the albino alligator" 
- Headline: "CCA artwork celebrating Claude's 30th birthday go viral"
- Intro: "Students and faculty design limited-edition screen prints and lead drawing workshops to celebrate Claude's, California Academy of Sciences' beloved albino alligator, 30th birthday."

### Authentic Language Guidelines

#### Verification Requirements for Impact Claims
Before using terms like "viral," "trending," or "worldwide":
- **Social media metrics**: Minimum engagement thresholds
- **Media pickup**: Multiple outlet coverage required
- **Geographic reach**: Specific regions/countries identified

#### Grounded Alternative Phrases
| Instead of | Use |
|------------|-----|
| "goes viral" | "gains significant attention online" |
| "trending across Instagram" | "shared widely on Instagram" |
| "worldwide viewers" | "international audience" |
| "breaking the internet" | "generating enthusiastic response" |
| "everyone is talking" | "sparking conversation" |

### Conciseness Best Practices

#### Sentence Structure Guidelines
- **Target length**: 15-20 words per sentence
- **Maximum acceptable**: 25 words
- **Action threshold**: Flag sentences over 25 words for revision

#### Word Economy Strategies
1. **Remove unnecessary qualifiers**: "very," "really," "quite"
2. **Combine related clauses**: Use semicolons instead of "and"
3. **Choose specific verbs**: "design" instead of "work to create"
4. **Eliminate redundant pairs**: "each and every" → "each"

## Implementation in CMS

### Auto-Suggestions Feature
When validation detects issues, provide specific suggestions:

**For Redundancy**:
- "The word 'alligator' appears in both headline and intro. Consider using 'Claude' in the headline."

**For Wordiness**:
- "This sentence is 28 words. Suggested revision: [shorter version]"

**For Hype Language**:
- "Consider replacing 'goes viral' with 'gains widespread attention'"

### Editorial Dashboard Metrics
Track and report on:
- Average sentence length per story
- Redundancy scores across fields
- Present vs. past tense usage
- Hype language frequency

### Progressive Enhancement
- **Phase 1**: Flag issues with explanations
- **Phase 2**: Suggest specific alternatives
- **Phase 3**: Auto-correct common patterns (with user approval)

## Training Integration

### Editor Guidelines
1. **First draft focus**: Get content down, worry about refinement second
2. **Review checklist**: Redundancy → Tense → Conciseness → Authenticity
3. **Cross-field review**: Read listing title + headline + intro as unit

### Writer Support
- **Real-time suggestions**: As they type
- **Pattern learning**: System learns from editor corrections
- **Best practice examples**: Showcase refined stories as models

## Quality Assurance Metrics

### Story Quality Indicators
- **Redundancy score**: <10% overlap between headline fields
- **Conciseness score**: Average sentence length <22 words
- **Present tense ratio**: >80% for news stories
- **Authentic language score**: <5% hype phrases per story

### Editorial Feedback Loop
- Track which suggestions editors accept/reject
- Adjust validation sensitivity based on feedback
- Generate monthly reports on common issues
- Update validation rules based on editorial patterns

This framework ensures our content maintains CCA's authentic voice while meeting professional journalism standards for clarity and impact.

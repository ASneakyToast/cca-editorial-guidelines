# CMS Implementation Notes
## Institutional Program & Exhibition Title Validation

**Document Version:** 1.0
**Last Updated:** November 2024
**For:** CMS/Web Development Team

---

## Overview

This document provides implementation guidance for adding validation rules to the CCA CMS to help content creators properly format institutional program and exhibition titles, particularly for Wattis Institute content.

---

## Priority Levels

### HIGH PRIORITY - Block Submission
**None for this formatting.**

*Rationale:* These are stylistic preferences, not critical errors. Blocking submission would be too disruptive to editorial workflow.

### MEDIUM PRIORITY - Warning with Override
Content creators should see warnings but can proceed if they believe the formatting is correct.

**Trigger warnings for:**
1. Wattis content with quoted programs/exhibitions
2. Exhibition titles in quotes near "exhibition" keywords
3. Series titles in quotes near "series" keywords

**Warning message format:**
```
⚠️ FORMATTING SUGGESTION

Detected: "Labor is on our mind"
Context: ...Wattis Institute's research program "Labor is on our mind"...

SUGGESTION: This appears to be a multi-event program and should be italicized.

Recommended change: *Labor is on our mind*

Reason: Multi-component programs at the Wattis Institute use italic formatting.

[Apply Suggestion] [Dismiss] [Learn More]
```

### LOW PRIORITY - Suggestion Only
**Trigger suggestions for:**
1. General formatting suggestions
2. Ambiguous cases where context is unclear

---

## Validation Implementation

### When to Run Validation

Run institutional formatting validation on these field types:
- **Introduction text fields**
- **Body copy fields**
- **Summary fields**
- **Any field that may contain exhibition/program titles**

### Validation Timing

**Real-time (as user types):**
- Character count warnings
- Basic format checks

**On blur/field exit:**
- Institutional formatting checks
- Cross-field validation

**Pre-submission:**
- Comprehensive validation report
- Final formatting check

---

## User Experience Flow

### 1. Detection Phase
When user enters text containing potential institutional titles:

```javascript
// Trigger on fields containing these patterns
const triggerPatterns = [
  /Wattis/i,
  /exhibition/i,
  /research program/i,
  /lecture series/i,
  /public programs/i,
  /Capp Street Project/i,
  /CAPL/i
];
```

### 2. Warning Display
Show inline warning with context:

```html
<div class="formatting-warning" role="alert">
  <div class="warning-header">
    <span class="icon">⚠️</span>
    <span class="title">Formatting Suggestion</span>
  </div>

  <div class="warning-body">
    <p><strong>Detected:</strong> "Labor is on our mind"</p>
    <p><strong>Context:</strong> ...research program "Labor is on our mind"...</p>
    <p><strong>Suggestion:</strong> Multi-event programs should be italicized.</p>
  </div>

  <div class="warning-actions">
    <button class="btn-primary" onclick="applyFix()">Apply Fix</button>
    <button class="btn-secondary" onclick="dismissWarning()">Dismiss</button>
    <a href="/style-guide#institutional-titles" target="_blank">Learn More</a>
  </div>
</div>
```

### 3. User Actions

**Option A: Apply Suggestion**
- Replace quoted text with italicized version
- Log acceptance for learning
- Hide warning

**Option B: Dismiss**
- Hide warning for this instance
- Don't show same warning again for this content
- Log dismissal for learning

**Option C: Learn More**
- Open style guide in new tab
- Keep warning visible
- Track which rules users need clarification on

---

## Code Implementation

### JavaScript Validation Functions

See `CCA-Content-Field-Validation-Rules.md` for complete validation functions:
- `validateWattisFormatting(text)`
- `validateExhibitionFormatting(text)`
- `validateSeriesFormatting(text)`
- `validateInstitutionalFormatting(text)` (comprehensive check)

### Integration Points

```javascript
// On field blur
document.querySelector('#body-copy').addEventListener('blur', function(e) {
  const text = e.target.value;
  const validation = validateInstitutionalFormatting(text);

  if (validation.warnings.length > 0) {
    displayFormattingWarnings(validation.warnings);
  }
});

// Apply fix function
function applyFix(fieldId, oldText, newText) {
  const field = document.querySelector(`#${fieldId}`);
  field.value = field.value.replace(oldText, newText);

  // Log the fix for analytics
  logFormattingFix({
    field: fieldId,
    oldText: oldText,
    newText: newText,
    timestamp: new Date()
  });

  // Re-validate
  validateField(field);
}

// Dismiss warning function
function dismissWarning(warningId) {
  // Store dismissal in session storage
  sessionStorage.setItem(`dismissed_${warningId}`, 'true');

  // Hide warning element
  document.querySelector(`#${warningId}`).style.display = 'none';

  // Log dismissal for learning
  logWarningDismissal({
    warningId: warningId,
    timestamp: new Date()
  });
}
```

---

## Learning Feature

### Track User Responses

Implement analytics to track:
1. **Acceptance rate** - How often users apply suggestions
2. **Dismissal patterns** - Which warnings get dismissed most
3. **Common errors** - Most frequently flagged patterns
4. **Field-specific issues** - Which fields have most problems

### Data Collection

```javascript
const formattingMetrics = {
  warnings: {
    shown: 0,
    accepted: 0,
    dismissed: 0
  },
  patterns: {
    'quoted_programs': { shown: 0, accepted: 0 },
    'quoted_exhibitions': { shown: 0, accepted: 0 },
    'quoted_series': { shown: 0, accepted: 0 }
  },
  fields: {
    'body_copy': { warnings: 0 },
    'introduction': { warnings: 0 },
    'summary': { warnings: 0 }
  }
};
```

### Adaptive Validation

Adjust validation sensitivity based on user behavior:

```javascript
function shouldShowWarning(warningType) {
  const dismissalRate = metrics.patterns[warningType].dismissed /
                        metrics.patterns[warningType].shown;

  // If dismissal rate > 80%, reduce sensitivity
  if (dismissalRate > 0.8) {
    return false; // Warning fatigue - this rule might be too strict
  }

  return true;
}
```

### Monthly Reports

Generate monthly reports showing:
- Total warnings shown vs. accepted
- Most common formatting issues
- Fields needing additional guidance
- Trends over time

---

## Database Schema

### Formatting Logs Table

```sql
CREATE TABLE formatting_validation_logs (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT,
  content_id INT,
  field_name VARCHAR(100),
  warning_type VARCHAR(50),
  detected_text TEXT,
  suggested_fix TEXT,
  user_action ENUM('accepted', 'dismissed', 'ignored'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_user_action ON formatting_validation_logs(user_action);
CREATE INDEX idx_warning_type ON formatting_validation_logs(warning_type);
CREATE INDEX idx_created_at ON formatting_validation_logs(created_at);
```

---

## Configuration

### Enable/Disable Validation

Allow admins to configure validation rules:

```javascript
const validationConfig = {
  institutional_formatting: {
    enabled: true,
    priority: 'medium',
    fields: ['introduction', 'body_copy', 'summary'],

    rules: {
      wattis_programs: { enabled: true, autofix: false },
      exhibitions: { enabled: true, autofix: false },
      series: { enabled: true, autofix: false }
    }
  }
};
```

### Admin Interface

Provide UI for adjusting:
- Which rules are active
- Priority levels
- Auto-fix behavior
- Warning message templates

---

## Testing

### Test Cases

```javascript
// Test Case 1: Quoted program that should be italicized
test('detects quoted Wattis programs', () => {
  const text = 'The research program "Labor is on our mind" features...';
  const result = validateWattisFormatting(text);
  expect(result.warnings.length).toBeGreaterThan(0);
  expect(result.warnings[0]).toContain('should be italicized');
});

// Test Case 2: Correctly formatted program
test('allows italicized programs', () => {
  const text = 'The research program *Labor is on our mind* features...';
  const result = validateWattisFormatting(text);
  expect(result.warnings.length).toBe(0);
});

// Test Case 3: Individual event with quotes (correct)
test('allows quoted individual events', () => {
  const text = 'The talk "Labor History Bike Tour" will be held...';
  const result = validateWattisFormatting(text);
  expect(result.warnings.length).toBe(0);
});

// Test Case 4: Edge case - false positive
test('does not flag non-institutional quoted text', () => {
  const text = 'He said "this is interesting" about the program.';
  const result = validateWattisFormatting(text);
  expect(result.warnings.length).toBe(0);
});
```

---

## Performance Considerations

### Optimization Strategies

1. **Debounce validation** - Don't run on every keystroke
   ```javascript
   const debouncedValidation = debounce(validateInstitutionalFormatting, 500);
   ```

2. **Cache results** - Store validation results temporarily
   ```javascript
   const validationCache = new Map();
   ```

3. **Limit context scanning** - Only scan ±50 characters around matches

4. **Progressive enhancement** - Validation works but page functions without it

---

## Rollout Plan

### Phase 1: Soft Launch (Week 1-2)
- Enable validation for admin users only
- Collect feedback
- Adjust sensitivity

### Phase 2: Limited Release (Week 3-4)
- Enable for editorial team
- Monitor acceptance/dismissal rates
- Refine warning messages

### Phase 3: Full Deployment (Week 5+)
- Enable for all content creators
- Generate first monthly report
- Plan improvements based on data

---

## Support & Documentation

### Help Documentation

Create help articles:
1. "Understanding Institutional Title Formatting"
2. "Why am I seeing formatting warnings?"
3. "How to format Wattis Institute programs"

### In-App Guidance

Provide contextual help:
- Tooltip on warning icon
- Link to style guide section
- Examples in help panel

### Training Materials

Use for training:
- `CCA-Common-Formatting-Errors-Quick-Reference.md`
- `CCA-Title-Formatting-Quick-Reference-Card.md`

---

## Contact & Questions

**Technical Implementation:**
- CMS Development Team

**Editorial Rules:**
- Marketing & Communications: communications@cca.edu
- Antonio Campos: antonio.campos@cca.edu

**Style Guide Maintenance:**
- Refer to `CCA-Editorial-Style-Guide.md`

---

## Changelog

**Version 1.0 (November 2024)**
- Initial implementation notes
- Validation functions defined
- UX flow documented
- Testing framework established

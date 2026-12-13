# E-Portfolio Quality Assurance Log

**Project:** CCCS 101 E-Portfolio  
**Date:** December 13, 2026

## 1. Visual Testing
- [x] Home page
- [x] About page
- [x] Projects page
- [x] Domains page
- [x] Reflections page
- [x] Contact page

**Result:** All six pages displayed correctly.

## 2. Responsive Testing
Tested the Home page at different viewport widths.

| Width | Result |
|---|---|
| 320px | Passed |
| 375px | Passed |
| 768px | Passed |
| 1280px | Passed |

**Result:** Content remained visible without horizontal scrolling.

## 3. Keyboard Accessibility
- [x] Tab navigation
- [x] Shift + Tab navigation
- [x] Visible keyboard focus indicator
- [x] Skip link appears
- [x] Skip link navigates to main content

**Result:** Passed.

## 4. Browser Compatibility
Tested using Chrome and a second browser.

- [x] Home page
- [x] About page
- [x] Projects page

**Result:** Pages displayed correctly in both browsers.

## 5. Code Validation
- [x] index.html
- [x] about.html
- [x] projects.html
- [x] domains.html
- [x] reflections.html
- [x] contact.html
- [x] css/style.css

**Result:** No HTML or CSS validation errors found.

## 6. Lighthouse Accessibility Audit

| Page | Score |
|---|---:|
| Home | 100 |
| About | 100 |
| Projects | 96 |
| Domains | 96 |
| Reflections | 96 |
| Contact | 100 |

**Observation:** Projects, Domains, and Reflections reported insufficient background and foreground color contrast.

**Overall Result:** All six pages achieved an Accessibility score of at least 96.
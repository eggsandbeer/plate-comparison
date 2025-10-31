# Small Dataset Performance Test Plan

## Purpose

Test pure typing and rendering performance with a clean, small dataset - no large JSON files bundled into the build. This ensures a fair comparison between React 18 + Plate v41 and React 19 + Plate v51.

**IMPORTANT**: Both apps must be built for production and run with `npm run build && npm start` to get accurate performance metrics. Dev servers have hot reloading and debugging overhead that skews results.

## Test Paragraph (500+ characters)

The quick brown fox jumps over the lazy dog. This sentence contains every letter of the alphabet and is commonly used for testing. Performance testing requires realistic user interactions that simulate actual typing behavior in a text editor. We need to measure how quickly the editor can handle character insertion, DOM updates, and re-rendering of content. This paragraph should be long enough to test the editor's performance under sustained typing load. Additional text here to make this even longer and more realistic for performance testing purposes. The goal is to see how React 18 and React 19 handle rapid text insertion and whether there are any noticeable performance differences between the two versions when dealing with editor rendering and updates.

## Test Execution

### Performance Metrics to Capture

**Page Load (via Performance API)**:

- First Paint (FP)
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)
- DOM Content Loaded
- Load Complete

**Typing/Editing (via Performance.now())**:

- Time before text insertion
- Time after text insertion
- Time after render settles
- Total interaction duration

### Test 1: React 18 (localhost:3001)

1. Navigate to `http://localhost:3001`
2. Capture page load metrics (FCP, LCP, DOM timing)
3. Wait for page to be fully loaded
4. Focus the editor by clicking into the textbox
5. Mark performance timestamp BEFORE text insertion
6. Insert the entire test paragraph into the editor
7. Mark performance timestamp AFTER text insertion
8. Wait 1 second for rendering to settle
9. Capture final metrics and calculate interaction duration

### Test 2: React 19 (localhost:3000)

1. Navigate to `http://localhost:3000`
2. Capture page load metrics (FCP, LCP, DOM timing)
3. Wait for page to be fully loaded
4. Focus the editor by clicking into the textbox
5. Mark performance timestamp BEFORE text insertion
6. Insert the entire test paragraph into the editor
7. Mark performance timestamp AFTER text insertion
8. Wait 1 second for rendering to settle
9. Capture final metrics and calculate interaction duration

## Metrics to Capture

### Page Load Metrics

- **LCP** (Largest Contentful Paint) - when main content appears
- **TTFB** (Time to First Byte) - server response time
- **CLS** (Cumulative Layout Shift) - visual stability

### Typing/Interaction Metrics

- **INP** (Interaction to Next Paint) - responsiveness during typing
- **Render duration** - time to update DOM after text insertion
- **Layout recalculation** - style/layout computation time
- **JavaScript execution** - scripting time during interaction

## Results

### React 18 Results

_To be filled after test execution_

### React 19 Results

_To be filled after test execution_

## Comparison

_To be filled after both tests complete_

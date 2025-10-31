# Large Dataset Performance Test Plan

## Purpose

Test performance with a large real-world dataset (AMC-2.json) to compare:

- React 18 + Plate v41 (no chunking) vs React 19 + Plate v51 (with chunking)
- Page load performance with large documents
- Text insertion and rendering performance during editing

**IMPORTANT**: Both apps must be built for production and run with `npm run build && npm start` to get accurate performance metrics.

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

### Test 1: React 19 (localhost:3000)

1. Navigate to `http://localhost:3000`
2. Capture page load metrics (FCP, LCP, DOM timing)
3. Wait for page to be fully loaded with AMC-2 data
4. Scroll to a section in the middle of the document
5. Focus the editor by clicking into a paragraph
6. Mark performance timestamp BEFORE text insertion
7. Insert the entire test paragraph into the editor
8. Mark performance timestamp AFTER text insertion
9. Wait 1 second for rendering to settle
10. Capture final metrics and calculate interaction duration

### Test 2: React 18 (localhost:3001)

1. Navigate to `http://localhost:3001`
2. Capture page load metrics (FCP, LCP, DOM timing)
3. Wait for page to be fully loaded with AMC-2 data
4. Scroll to a section in the middle of the document
5. Focus the editor by clicking into a paragraph
6. Mark performance timestamp BEFORE text insertion
7. Insert the entire test paragraph into the editor
8. Mark performance timestamp AFTER text insertion
9. Wait 1 second for rendering to settle
10. Capture final metrics and calculate interaction duration

## Expected Differences

### React 19 + Plate v51 Advantages:

- **Chunking enabled**: Editor content split into chunks of 1000 blocks
- **Content-visibility**: Browser skips rendering off-screen chunks
- **Slate 0.118**: Latest optimizations (Immer removal, improved useSlate, etc.)
- **React 19**: Improved rendering and reconciliation

### React 18 + Plate v41 Limitations:

- **No chunking**: Slate 0.112 doesn't support chunking
- **Full DOM rendering**: All blocks rendered even if off-screen
- **Older Slate optimizations**: Pre-chunking architecture

## Results

### React 19 Results

_To be filled after test execution_

### React 18 Results

_To be filled after test execution_

## Comparison

_To be filled after both tests complete_

wite your results to a new file called - test-run-results.md in this dir and you can overweirte the contents of the file if anything exisrts in rthere.

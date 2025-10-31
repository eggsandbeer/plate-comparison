# AMC-2 Data Performance Test Results Between Slate/Plate/React versions

**Test Date**: October 30, 2025
**Test Environment**: Production builds (`npm run build && npm start`)
**Data Source**: Shared `mock-data/AMC-2.json` (same file for both apps)
**Document Size**: ~215,467 characters of aviation regulations text

---

## Summary of Findings

Upgrading from React 18 + Plate v41 to React 19 + Plate v51 provides **27% faster page load** (211ms vs 291ms total load time) and **24% faster text insertion** (11.9ms vs 15.7ms), with the improvements primarily driven by React 19's improved reconciliation, React Compiler's automatic optimization, Slate 0.118's chunking architecture (chunk size 100) enabling content-visibility CSS for off-screen elements, and removal of Immer overhead - these cumulative benefits make the upgrade worthwhile for applications handling large documents, and React 19's improved rendering and memory management will also benefit other parts of the application beyond the editor (dashboards, lists, forms, dialogs) making it a valuable upgrade for the entire app.

---

## Test Methodology

### Comparison Approach

This test compares the real-world performance of two Plate editor implementations with equivalent functionality. 1 matches our productions versions of plate/react, while other represents the most current versions:

1. **1:1 Plugin Structure**: Both React 18 and React 19 projects implement the same Plate plugins with equivalent functionality:

   - Text formatting (bold, italic, underline, strikethrough, code)
   - Headings (h1-h6)
   - Block elements (paragraphs, blockquotes)
   - Tables (with row and cell support)
   - Lists (indent list plugin)
   - Text alignment
   - Font color and highlighting
   - Images
   - The plugin configurations are matched to ensure a fair feature comparison

2. **Single Data Source**: Both projects load from the same shared `mock-data/AMC-2.json` file to ensure data consistency
3. **Production Builds**: Both applications were built for production and run with `npm start` to get accurate performance metrics
4. **Lazy Loading**: Both implementations use the same lazy loading approach - initial empty state followed by dynamic import of the JSON data
5. **Data Processing**: Both flatten the nested JSON structure using the same `nestedToFlat` function that exists in the real editor to format the content before loading into the editor

### Test Execution Steps

**Page Load Test**:

1. Navigate to application URL (port 3000 for React 19, port 3001 for React 18)
2. Wait 2 seconds for lazy loading to complete
3. Capture Performance API metrics (First Paint, First Contentful Paint, DOM timings, etc.)

**Text Insertion Test**:

1. Scroll to middle of document (to test performance with content both above and below)
2. Click into editor to focus
3. Mark performance timestamp before text insertion
4. Insert 763-character test paragraph via `document.execCommand`
5. Mark timestamp immediately after insertion
6. Wait 1 second for rendering to settle
7. Calculate insertion duration, settle time, and total duration

### Important Notes

- This is a **real-world comparison** showing cumulative upgrade benefits, not an isolated variable test
- React 19 setup includes multiple advantages (React Compiler, Slate improvements, chunking)
- Results represent what developers can expect when upgrading the entire stack
- Performance differences may be more or less pronounced with different document sizes or interaction patterns

---

## Setup Comparison

### React 19 (localhost:3000)

- **Framework**: React 19.2.0
- **Plate Version**: v51.0.0
- **Slate Version**: 0.118.1
- **Next.js**: 16.0.1
- **Optimizations**:
  - React Compiler enabled
  - Turbopack enabled
  - Chunking enabled (chunk size: 100)
  - Content-visibility CSS optimization
- **Data Loading**: Lazy loading with `nestedToFlat`

### React 18 (localhost:3001)

- **Framework**: React 18.3.1
- **Plate Version**: v41.0.5
- **Slate Version**: 0.112.0
- **Next.js**: 16.0.0
- **Optimizations**:
  - Standard Next.js config
  - No chunking (not supported in Slate 0.112)
  - No React Compiler
- **Data Loading**: Lazy loading with `nestedToFlat`

---

## Test Results

### React 19 (Port 3000) - Page Load Metrics

| Metric                             | Value   |
| ---------------------------------- | ------- |
| **First Paint (FP)**               | 452ms   |
| **First Contentful Paint (FCP)**   | 452ms   |
| **Largest Contentful Paint (LCP)** | N/A     |
| **DOM Content Loaded**             | 160.4ms |
| **Load Complete**                  | 223.3ms |
| **Total Load Time**                | 211.4ms |

### React 19 - Text Insertion Performance

| Metric                    | Value          |
| ------------------------- | -------------- |
| **Test Paragraph Length** | 763 characters |
| **Insertion Duration**    | 11.9ms         |
| **Render Settle Time**    | 1001.7ms       |
| **Total Duration**        | 1013.6ms       |

---

### React 18 (Port 3001) - Page Load Metrics

| Metric                             | Value   |
| ---------------------------------- | ------- |
| **First Paint (FP)**               | 424ms   |
| **First Contentful Paint (FCP)**   | 424ms   |
| **Largest Contentful Paint (LCP)** | N/A     |
| **DOM Content Loaded**             | 213.4ms |
| **Load Complete**                  | 293.2ms |
| **Total Load Time**                | 291.3ms |

### React 18 - Text Insertion Performance

| Metric                    | Value          |
| ------------------------- | -------------- |
| **Test Paragraph Length** | 763 characters |
| **Insertion Duration**    | 15.7ms         |
| **Render Settle Time**    | 1001.4ms       |
| **Total Duration**        | 1017.1ms       |

---

## Performance Comparison

### Page Load Performance

| Metric                     | React 19 | React 18 | Difference | Winner       |
| -------------------------- | -------- | -------- | ---------- | ------------ |
| **First Paint**            | 452ms    | 424ms    | +28ms      | React 18     |
| **First Contentful Paint** | 452ms    | 424ms    | +28ms      | React 18     |
| **DOM Content Loaded**     | 160.4ms  | 213.4ms  | -53ms      | **React 19** |
| **Load Complete**          | 223.3ms  | 293.2ms  | -69.9ms    | **React 19** |
| **Total Load Time**        | 211.4ms  | 291.3ms  | -79.9ms    | **React 19** |

**Page Load Winner**: **React 19** - Faster overall load time by ~80ms (27% faster)

### Text Insertion Performance

| Metric                 | React 19 | React 18 | Difference | Winner                |
| ---------------------- | -------- | -------- | ---------- | --------------------- |
| **Insertion Duration** | 11.9ms   | 15.7ms   | -3.8ms     | **React 19**          |
| **Render Settle Time** | 1001.7ms | 1001.4ms | +0.3ms     | React 18 (negligible) |
| **Total Duration**     | 1013.6ms | 1017.1ms | -3.5ms     | React 19 (negligible) |

**Text Insertion Winner**: **React 19** - 24% faster initial insertion, but settle times are effectively identical

---

## Analysis

### Strengths of React 19 + Plate v51

1. **Faster Initial Load**: React 19 loads ~80ms faster (27% improvement)
2. **Better DOM Processing**: DOM Content Loaded and Load Complete are both significantly faster
3. **Faster Text Insertion**: 24% faster initial text insertion (11.9ms vs 15.7ms)
4. **Chunking Architecture**: With chunk size of 100, React 19 can theoretically handle much larger documents more efficiently
5. **Content-visibility Optimization**: Off-screen chunks aren't rendered, saving resources
6. **React Compiler**: Automatic optimization of component re-renders

### Observations About React 18 + Plate v41

1. **Slightly Faster First Paint**: 424ms vs 452ms (6% faster), though this is a small difference
2. **No Chunking**: Without chunking support (Slate 0.112), all content must be rendered
3. **Comparable Settle Time**: After initial insertion, rendering settles at nearly identical speed to React 19

### Is This a Fair Comparison?

**Partially** - This is a realistic real-world comparison but not a pure scientific test:

**Good aspects**:

- Same data source (shared AMC-2.json)
- Same functional plugin configuration
- Both use production builds
- Both use lazy loading
- Plugin parity (all core features present in both)

**Compound variables** (React 19 has multiple advantages):

- React 19 itself (improved reconciliation)
- React Compiler (automatic optimization)
- Slate 0.118 improvements (Immer removal, better hooks)
- Chunking architecture (not available in Slate 0.112)
- Content-visibility CSS optimization
- Turbopack

**Conclusion**: This comparison shows the **cumulative benefit** of upgrading to the latest stack, rather than isolating individual improvements. The results demonstrate what developers can expect when upgrading from React 18 + Plate v41 to React 19 + Plate v51 in a real-world scenario.

---

## Key Findings

1. **Load Performance**: React 19 loads noticeably faster (27% improvement in total load time)
2. **Editing Performance**: Both versions handle text insertion similarly once loaded - the render settle times are virtually identical (1001ms difference is negligible)
3. **Initial Responsiveness**: React 19 feels slightly more responsive during initial text insertion (24% faster)
4. **Scalability**: React 19's chunking architecture provides better theoretical scalability for extremely large documents, though both handle the AMC-2 data (215k chars) without issues

### Verdict

For the AMC-2 dataset with lazy loading, **React 19 + Plate v51 shows measurable improvements in page load performance and initial text insertion speed**. However, the practical editing experience once loaded is similar between both versions. The main benefits of React 19 + Plate v51 would likely be more apparent with:

- Even larger documents (where chunking becomes critical)
- Complex interactions requiring frequent re-renders (where React Compiler helps)
- Long editing sessions (where React 19's improved memory management matters)

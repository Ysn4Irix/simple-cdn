# Logout & Upload Progress Bar - Implementation Plan

**Task Slug:** `logout-upload-progress`  
**Target:** Embedded Web Dashboard (`internal/web/static/index.html`)  
**Lead Agents:** `project-planner` → `frontend-specialist`  
**Applicable Skills:** `@brainstorming`, `@plan-writing`, `@antislop-ui`, `@antislop-human`, `@antislop-layoutmobile`, `@clean-code`

---

## 1. Overview & Objective

Enhance the embedded Web Dashboard UX with two complementary improvements:
1. **Logout Button:** Give users a one-click way to clear their saved CDN password from both memory and `localStorage`, reset the UI input, and clear authenticated file state.
2. **Real-Time Upload Progress Bar:** Replace opaque toast-only upload waiting with a live byte-level progress indicator using `XMLHttpRequest` (`xhr.upload.onprogress`), showing percentage, file counter for batches, and visual completion/error feedback.

---

## 2. Requirements & Scope

### A. Logout Flow (P0)
- **Logout Control:** Add a **Logout** button (`#logoutBtn`, `.btn-danger` or `.btn-secondary`) inside `.auth-bar` alongside `#cdnPassword` and **Save**.
- **State Cleanup (`logout()`):**
  - Clear `activePassword = ""` and clear `#cdnPassword.value = ""`.
  - Remove `"cdn_password"` and legacy `"cdn_api_key"` keys from `localStorage`.
  - Clear `hostedFiles = []` and re-evaluate `loadFiles()` (or render an unauthenticated prompt) so previously loaded private file listings do not linger on screen.
  - Display toast feedback (`"Logged out — password cleared"`).
- **Mobile & Contrast Compliance:** Ensure `#logoutBtn` wraps or aligns cleanly under `@media (max-width: 720px)` without overflowing horizontally or shrinking tap targets below usable size.

### B. Upload Progress Bar (P0)
- **True Byte-Level Tracking (`XMLHttpRequest`):**
  - Replace `fetch("/api/upload", ...)` in `handleBatchUpload(files)` with a Promise-wrapped `XMLHttpRequest` helper (`uploadSingleFile(file, targetPath, onProgress)`).
  - Bind `xhr.upload.addEventListener("progress", ...)` when `e.lengthComputable` is true to compute exact percentage (`0%–100%`) and uploaded bytes / total bytes.
- **Progress UI Component:**
  - Accessible progress bar (`role="progressbar"`, `aria-valuemin="0"`, `aria-valuemax="100"`, `aria-valuenow`, smooth width transition) rendered cleanly inside `.upload-card` (or a dedicated status strip directly beneath `#dropZone`).
  - Displays current filename, batch index (e.g., `2 / 5` when uploading multiple files), percentage (`64%`), and uploaded size (`1.4 MB / 2.2 MB`).
  - Adapts seamlessly to both Dark (`[data-theme="dark"]`) and Light (`[data-theme="light"]`) tokens.
- **Error & Completion Handling:**
  - Smoothly clears/hides the progress bar briefly after completion (or transitions to an error state if a request fails / returns `401` / `413`).
  - Prevents overlapping clicks/submissions or resets `#fileInput` cleanly once the batch finishes.

---

## 3. Technical Design

### A. `XMLHttpRequest` Upload Helper
```javascript
function uploadFileWithProgress(formData, onProgress) {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.open("POST", "/api/upload", true);
    if (activePassword) {
      xhr.setRequestHeader("X-CDN-Password", activePassword);
    }

    xhr.upload.addEventListener("progress", e => {
      if (e.lengthComputable && onProgress) {
        onProgress(e.loaded, e.total);
      }
    });

    xhr.addEventListener("load", () => {
      let result = {};
      try {
        result = JSON.parse(xhr.responseText || "{}");
      } catch (_) {}
      if (xhr.status >= 200 && xhr.status < 300) {
        resolve(result);
      } else {
        reject(new Error(result.error || `Upload failed (${xhr.status})`));
      }
    });

    xhr.addEventListener("error", () => reject(new Error("Network error during upload")));
    xhr.open && xhr.send(formData); // single xhr.send(formData)
  });
}
```
*(In implementation, `xhr.open` is called once before `send(formData)`, plus `abort` support if cancellation is enabled.)*

### B. Batch & Total Progress Calculation
For a batch of `N` files with total size `totalBatchBytes = sum(file.size)`:
- Completed bytes from prior files + current file's `e.loaded` (clamped to `file.size`) yields overall batch percentage:
  `overallPct = Math.min(100, Math.round(((completedBytes + loaded) / totalBatchBytes) * 100))`
- Single-file uploads simply track `0% -> 100%` directly on that file's byte count.

---

## 4. Phase-by-Phase Task Breakdown

### Phase 1: Header Auth Bar & Logout Action (`internal/web/static/index.html`)
- [x] Add `#logoutBtn` in `.auth-bar` and update `.auth-bar` responsive CSS (`@media (max-width: 720px)`).
- [x] Implement `logout()` and `updateAuthUI()` to manage saved-password state, clear `localStorage`, empty table state, and focus management.

### Phase 2: Upload Progress Component & Styling (`internal/web/static/index.html`)
- [x] Add semantic progress bar markup (`#uploadProgressContainer`, `#uploadProgressTrack`, `#uploadProgressFill`, `#uploadProgressLabel`, `#uploadProgressBytes`, `#uploadProgressPercent`, `#cancelUploadBtn`) with ARIA attributes.
- [x] Style progress track and fill using CSS custom properties (`--border`, `--accent`, `--success`, `--danger`, `--text`, `--text-muted`) across light and dark modes.

### Phase 3: XHR Streaming Upload & Batch Integration (`internal/web/static/index.html`)
- [x] Implement `uploadFileWithProgress(formData, onProgress)` using `XMLHttpRequest` with `cancelUpload()` abort support.
- [x] Integrate byte-level overall + per-file progress updates into `handleBatchUpload(files)` (while retaining sequential rate-limit-safe execution).
- [x] Handle HTTP `401` / error / abort states gracefully without stalling the progress container.

### Phase 4: Verification & Testing
- [x] Verify Go formatting (`gofmt -l .`) and unit test suite (`go test -v ./...`).
- [x] Execute full live HTTP integration suite (`verify.ps1`).
- [x] Inspect desktop + mobile (`<= 720px`) layout and light/dark contrast.

---

## 5. Verification Checklist

| Check | Scenario | Expected Result |
|---|---|---|
| C1 | Click **Logout** with saved password | `#cdnPassword` clears, `cdn_password` removed from `localStorage`, file list clears/prompts auth |
| C2 | Click **Logout** on mobile (`375px` width) | `.auth-bar` fits without horizontal overflow; controls maintain accessible spacing |
| C3 | Upload single larger file | Progress bar animates smoothly from `0%` to `100%` showing filename & MB/KB progress |
| C4 | Drop/select multiple files (batch) | Progress bar displays active file index + combined byte progress across the batch |
| C5 | Upload fails (`401` wrong password or network error) | Progress bar reflects error state clearly and clears cleanly |
| C6 | Toggle Dark ↔ Light mode | Progress bar and Logout button maintain WCAG AA contrast |

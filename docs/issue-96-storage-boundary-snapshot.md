# Issue 96 Storage Boundary Snapshot

Date: 2026-07-02

## Objective

Route active app-level persistence access through `frontend/src/services/storage-service.js` / `SmartBooksPersistence` so local, backend, and hybrid modes have one storage boundary.

## Before And After Fix Report

| Area | Before | After |
|---|---|---|
| Local state existence check | `main.js` checked `localStorage.getItem(STORE_KEY)` directly to decide whether hybrid migration had browser-local data. | `SmartBooksPersistence.hasLocalState({ key: STORE_KEY })` now owns the check. |
| Startup local fallback load | `main.js` read and parsed `localStorage` directly for local startup fallback. | `loadLocalState()` now uses `SmartBooksPersistence.load()` when the storage service is available. |
| Manual safety copy | Dashboard fallback action saved a session copy through the storage service but wrote the local backup with direct `localStorage.setItem`. | The action now uses `SmartBooksPersistence.saveSessionCopy()` and `SmartBooksPersistence.backup()` for both safety copies. |
| Storage service API | No explicit local-existence helper existed. | `SmartBooksPersistence.hasLocalState()` centralizes the local key existence check and tracks storage errors. |
| Tests | Storage backend tests covered local/backend/hybrid mode isolation but not the local-existence boundary. | `tests/unit/storage-backend-service.test.js` now proves the storage service owns local state existence checks. |

## Remaining Direct Storage Access

| Location | Classification | Reason |
|---|---|---|
| `frontend/src/services/storage-service.js` | Storage boundary | Expected owner of browser `localStorage` and `sessionStorage` access. |
| `frontend/src/main.js` fallback branches | Defensive fallback | Used only if `SmartBooksPersistence` fails to load before `main.js`; comments now mark the fallback. |
| `frontend/src/runtime/stability-and-api.js` V59/V61 fallback branches | Defensive fallback | Used only if `SmartBooksPersistence` is unavailable; comments now mark the fallback. |
| Tests and Playwright helpers | Test-only | Fixtures intentionally seed, inspect, or clear browser storage. |
| Docs | Documentation | Mentions browser storage behavior and migration expectations. |

## Scope Notes

This slice does not remove every textual `localStorage` reference. It removes active app-owned local load/backup behavior from normal runtime paths and leaves defensive no-service fallback branches for compatibility.

## QC Results

| Check | Result |
|---|---|
| Storage backend unit tests | Passed: `node tests/unit/storage-backend-service.test.js` |
| Syntax and docs check | Passed: `npm run check` |
| Backend state API tests | Passed: `node tests/unit/backend-state-api.test.js` |
| Persistence runtime smoke | Passed: `npm run test:functional:persistence` |

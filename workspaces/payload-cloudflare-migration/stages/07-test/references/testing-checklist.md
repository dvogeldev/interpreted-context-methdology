# Testing Checklist

## Pre-Test Setup

- [ ] D1 database created locally
- [ ] R2 bucket created locally (if using media)
- [ ] All environment variables set
- [ ] Dependencies installed (`pnpm install`)

## Admin UI Tests

- [ ] Loads at `http://localhost:8787/admin`
- [ ] Login works
- [ ] Navigation between collections works
- [ ] No console errors on load

## CRUD Tests

For each collection:
- [ ] Create new item
- [ ] Read (list view)
- [ ] Update existing item
- [ ] Delete item
- [ ] Validation works (required fields, etc.)

## Media Tests (if Stage 04)

- [ ] Upload image
- [ ] Upload document
- [ ] Delete media
- [ ] Media displays correctly

## API Tests

- [ ] GET /api/posts returns JSON
- [ ] GET /api/posts/:id returns single item
- [ ] Query parameters work (?where[status][equals]=published)
- [ ] Auth-required endpoints reject unauthenticated requests

## Authentication Tests

- [ ] Login with valid credentials
- [ ] Login with invalid credentials fails
- [ ] Logout works
- [ ] Access control respects roles/permissions

## Log Review

- [ ] No errors in Wrangler terminal
- [ ] No errors in browser console
- [ ] No 500 errors in network tab
